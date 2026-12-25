### 题意简述
给定三个长度为 $n$ 的字符串 $A,B,C$，给定 $q$ 次询问，每次询问给定一个区间 $l,r$，将这三个串对应的区间 $[l,r]$ 的子串取出按照字典序排序后，再按照 $A,B,C$ 的顺序依次放回去，求最终字符串 $A',B',C'$。  
其中 $n,q\le 10^5$。
### 思路  
~~其实这一题让我无端联想到 TJOI 的排序。~~  
我们先考虑子问题：怎么排序三个串，最直接的方法就是两两比较共三次采用 hash+二分的方法进行比较。  
然后考虑怎么快速维护一个序列的 hash 值且能进行替换和子串查询的操作，然后很自然想到使用平衡树。  
于是我们用平衡树维护 hash 值然后直接分裂出来中间的那一段进行排序，然后再依次合并回去。  
那么这样的复杂度是 $O(n+q\log^2n)$ 的一个复杂度，显然还是可以接受的。   
我们的平衡树是由左-根-右来完成遍历操作的，那么 hash 值也要这么维护，所以就是：  
```cpp
#define ls tr[pos].lson
#define rs tr[pos].rson
void push_up(int pos){
  siz[pos]=siz[ls]+siz[rs]+1;
  hash[pos]=(hash[ls]*pw[1+siz[rs]]%mod+ch[pos]*pw[siz[rs]]%mod+hash[rs])%mod;
}
```  
然后我们正常的进行 hash 二分的比较就能够完成这一部分的代码了。  
```cpp
#define N 100005
int n,q;
struct node{
    char ch;
    int val,siz,hash,prio;
    int lson,rson;
}tr[N*4];
mt19937 rnd(0);
int tot=0;
int pw[N];
int New(char ch,int val){
    tr[++tot]={ch,val,1,ch,rnd(),0,0};
    return tot;
}
#define ls tr[pos].lson
#define rs tr[pos].rson
void push_up(int pos){
    tr[pos].siz=tr[ls].siz+tr[rs].siz+1;
    tr[pos].hash=(tr[ls].hash*pw[1+tr[rs].siz]%mod+tr[pos].ch*pw[tr[rs].siz]%mod+tr[rs].hash)%mod;
}
void split(int pos,int& l,int& r,int val){
    if(!pos)return l=r=0,void();
    if(tr[pos].val<=val)l=pos,split(rs,rs,r,val);
    else r=pos,split(ls,l,ls,val);
    push_up(pos);
}
int merge(int l,int r){
    if(!l||!r)return l|r;
    if(tr[l].prio>tr[r].prio)return tr[l].rson=merge(tr[l].rson,r),push_up(l),l;
    else return tr[r].lson=merge(l,tr[r].lson),push_up(r),r;
}
int rt_tot=0;
int rt[5];
int stk[N],top=0;
int L[5],R[5],mid[5];
void build(){
    string s;
    cin>>s;
    top=0;
    ulp(i,1,n){
        int pos=New(s[i-1],i);
        int lst=0;
        while(top&&tr[stk[top]].prio<tr[pos].prio)lst=stk[top--];
        ls=lst;
        if(top)tr[stk[top]].rson=pos;
        stk[++top]=pos;
    }
    rt[++rt_tot]=stk[1];
    function<void(int)> dfs = [&](int pos){
        if(!pos)return ;
        dfs(ls),dfs(rs),push_up(pos);
    };
    dfs(rt[rt_tot]);
}
char get(int &rt,int val){
    int tpl,tpr,mid;
    split(rt,tpl,tpr,val-1);
    split(tpr,mid,tpr,val);
    char ans=tr[mid].ch;
    rt=merge(merge(tpl,mid),tpr);
    return ans;
}
bool cmp(int &rt1,int &rt2,int l,int r){
    int ans=r,tpl,tpr,hash1,hash2,ch1,ch2;
    bool flg=false; 
    while(l<=r){
        int mid=(l+r)>>1;
        split(rt1,tpl,tpr,mid);
        hash1=tr[tpl].hash;
        rt1=merge(tpl,tpr);
        split(rt2,tpl,tpr,mid);
        hash2=tr[tpl].hash;
        rt2=merge(tpl,tpr);
        if(hash1!=hash2)ans=mid,r=mid-1;
        else l=mid+1;
    }
    return get(rt1,ans)<get(rt2,ans);
}
void work(int l,int r){
    ulp(i,1,3)split(rt[i],L[i],R[i],l-1),split(R[i],mid[i],R[i],r);
    if(cmp(mid[2],mid[1],l,r))swap(mid[1],mid[2]);
    if(cmp(mid[3],mid[1],l,r))swap(mid[1],mid[3]);
    if(cmp(mid[3],mid[2],l,r))swap(mid[2],mid[3]);
    ulp(i,1,3)rt[i]=merge(merge(L[i],mid[i]),R[i]);
}
void print(int pos){
    if(!pos)return ;
    print(ls),cout<<tr[pos].ch,print(rs);
}
signed main() {
    ios::sync_with_stdio(false);
    cin.tie(0),cout.tie(0);
    cin>>n>>q;
    pw[0]=1;
    ulp(i,1,n)pw[i]=pw[i-1]*133%mod;
    ulp(i,1,3)build();
    while(q--){
        int l,r;
        cin>>l>>r;
        work(l,r);
    }
    ulp(i,1,3)print(rt[i]),cout<<'\n';
    return 0;
}
```
然后被狠狠卡常了...  
我们继续沿着上面那个思路想，考虑一个性质，就是我们的 $l,r$ 作用在三个串的同一个位置。考虑我们只要将三棵平衡树建成一样的（即采用相同的 `prio`），那么就可以实现在同一个位置上进行类似主席树上二分的一个操作，这样的话，我们甚至可以少掉一个二分的 $\log$！这样 `cmp` 的复杂度被降到了 $O(\log n)$。  
总复杂度变为 $O(q\log n)$。  
实际上也可以直接采用建立三棵动态开点线段树的方法，交换的时候直接交换对应的子树即可，但是我这里已经有了第一版的平衡树代码，所以改成平衡树也很快就先采用平衡树，线段树代码可以参考 wishapig 大佬的题解。  
以下是需要修改的部分。  
```cpp
int prio[N];
int New(char ch,int val){
    tr[++tot]={ch,val,1,ch,prio[val],0,0};
    return tot;
}
bool cmp(int rt1,int rt2){
    while(rt1){
        if(tr[rt1].hash==tr[rt2].hash)return 0;
        int l1=tr[rt1].lson,l2=tr[rt2].lson;
        if(tr[l1].hash!=tr[l2].hash){rt1=l1,rt2=l2;continue;}
        if(tr[rt1].ch!=tr[rt2].ch)return tr[rt1].ch<tr[rt2].ch;
        rt1=tr[rt1].rson,rt2=tr[rt2].rson;
    }
    return 0;
}
ulp(i,1,n)prio[i]=i;
shuffle(prio+1,prio+n+1,rnd);  
```
至此，我们通过本题。  
[完整代码自取](https://www.luogu.com.cn/paste/oqjwfj0f)。
