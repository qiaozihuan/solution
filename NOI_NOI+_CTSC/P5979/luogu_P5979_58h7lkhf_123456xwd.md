ZJ 上课讲的题目，是题解区都没有的解法，记录一下。

首先，考虑最基础的 dp，设 $f_i$ 表示将 $[1,i]$ 最多划分为多少段以及对应的方案数，考虑一个转移 $f_{i-1}\to f_j$，则要满足：
$$
\max_{x=i}^j\{c_x\}\le j-i+1\le \min_{x=i}^j\{d_x\}
$$
考虑固定一个 $j$，随着 $i$ 的变小，$j-i+1$ 变大，而 $\min_{x=i}^j\{d_x\}$ 变小，也就是我们可以预处理一个 $p_j$，表示最小的符合要求的 $i$，且 $p$ 显然是单调不降的，双指针和 `multiset` 维护一下即可。

那么，我们的限制变为：
$$
\max_{x=i}^j\{c_x\}\le j-i+1\\
p_{j}\le i< j
$$
考虑那一坨取 $\max$，由此建立一个笛卡尔树。

在上面做分治，假设当前在节点 $u$，对应的区间为 $[L_u,R_u]$，先递归左子树，再从左区间到右区间转移，最后递归右子树，考虑如何转移。

此时继续改写限制，此时那一坨 $\max$ 就变为了 $c_u$，则要满足：
$$
\max(L_u,p_j)\le i\le \min(u,j-c_u+1)
$$
开始分讨，去掉 $\max,\min$：

1. $L_u>p_j,u\ge j-c_u+1$：

   此时对于 $j$ 的限制为：$u\le j\le \min(k-1,u+c_u-1)$。

   其中 $k$ 表示最小的满足 $j\in[u,R_u],p_j\ge L_u$，二分找到他，时间为 $\mathcal{O}(n\log n)$。

   而 $i$ 的限制在于 $L_u\le i\le j-c_u+1$。

   发现，随着 $j$ 的变大，$i$ 的取值范围也是对应不断变大的，对于最初的 $j$，用线段树找到对应有贡献的 $i$，随后每次 $\mathcal{O}(1)$ 的增加即可，若 $i$ 达到了 $u$，在线段树上区间修改即可。 

   注意，若一开始没有符合限制的 $i$，我们可以 $\mathcal{O}(1)$ 求得使得其符合限制的 $j$。

   每次的时间复杂度上界为 $\mathcal{O}(\min(u-L_u,R_u-u))+\mathcal{O}(\log n)$，前者的复杂度分析类似启发式合并，算上线段树，时间复杂度为 $\mathcal{O}(n\log^2 n)$。

2. $L_u>p_j,u<j-c_u+1$：

   此时对于 $j$ 的限制为 $u+c_u-1<j<k$。

   此时对于 $i$ 的限制为 $i\in[L_u,u]$。

   线段树区间查询和区间修改即可，时间复杂度为 $\mathcal{O}(n\log n)$。

3. $L_u\le p_j$：

   此时对于 $j$ 的限制为 $k\le j\le R_u$。

   而 $i$ 的限制为 $p_j\le i\le \min(u,j-c_u+1)$，看似又要进行烦人的分讨，但由于你的 $i\le u$，那么有一个隐含条件就是 $p_j\le u$。

   那么，总体来看，就是要求 $L_u\le p_j\le u\le j\le R_u$。

   则对于一个 $(p_j,j)$，顶多只会在一个 $u$ 内计算到贡献，而 $p_j$ 单调不降，可以二分出来一个合法的区间，然后暴力遍历+线段树区间查询即可，时间复杂度为 $\mathcal{O}(n\log n)$。

综上，我们总算是做完了这道题目，总时间复杂度为 $\mathcal{O}(n\log^2 n)$，不过应该跑不满。

细节较多，请注意一些边界条件。

```c++
#include<bits/stdc++.h>
#define ull unsigned long long
#define ll long long
#define p_b push_back
#define m_p make_pair
#define pii pair<int,int>
#define f first
#define g second
#define ls k<<1
#define rs k<<1|1
#define mid ((l+r)>>1)
#define gcd __gcd;
#define lowbit(x) (x&(-x))
using namespace std;
int rd(){
    int x=0,f=1; char ch=getchar();
    for(;ch<'0'||ch>'9';ch=getchar())if (ch=='-') f=-1;
    for(;ch>='0'&&ch<='9';ch=getchar())x=(x<<1)+(x<<3)+(ch^48);
    return x*f;
}
void write(int x){
    if(x>9) write(x/10);
    putchar('0'+x%10);
}
const int N=1e6+5,INF=0x3f3f3f3f,mod=1e9+7;
int add(int x,int y){
    return x+y<mod?x+y:x+y-mod;
}
pii operator+ (const pii &x,const pii &y){
    if(!x.g&&!y.g) return m_p(-INF,0);
    if(!x.g||!y.g) return x.g?x:y;
    if(x.f==y.f) return m_p(x.f,add(x.g,y.g));
    return x.f>y.f?x:y;
}
struct seg{
    pii a[N<<2],tag[N<<2];
    bool flag[N<<2];
    void calc(int k,pii w){flag[k]=1,a[k]=a[k]+w,tag[k]=tag[k]+w;}
    void push_down(int k){if(flag[k])calc(ls,tag[k]),calc(rs,tag[k]),flag[k]=0,tag[k]=m_p(-INF,0);}
    void push_up(int k){a[k]=a[ls]+a[rs];}
    void build(int k,int l,int r){
        a[k]=tag[k]=m_p(-INF,0);
        if(l==r)return;
        build(ls,l,mid);build(rs,mid+1,r);
    }
    void change(int k,int l,int r,int x,int y,pii w){
        if(x>y)return;
        if(x<=l&&r<=y){calc(k,w);return;}
        push_down(k);
        if(x<=mid)change(ls,l,mid,x,y,w);
        if(y>mid)change(rs,mid+1,r,x,y,w);
        push_up(k);
    }
    pii ask(int k,int l,int r,int x,int y){
        if(x>y) return m_p(-INF,0);
        if(x<=l&&r<=y) return a[k];
        push_down(k);
        if(y<=mid)return ask(ls,l,mid,x,y);
        if(x>mid)return ask(rs,mid+1,r,x,y);
        return ask(ls,l,mid,x,y)+ask(rs,mid+1,r,x,y);
    }
}T;
int n,d[N],c[N],p[N];
int sta[N],top,_l[N],_r[N];
multiset<int> s;
void dfs(int u,int L,int R){
    if(!u)return;
    dfs(_l[u],L,u-1);
    pii res,tmp;
    int k=lower_bound(p+u,p+R+1,L)-p,lj=u,rj=min(k-1,u+c[u]-1),li=L,ri=u-c[u]+1;
    if(li>ri)lj+=li-ri,ri=li;
    if(lj<=rj){//第一类转移
        res=T.ask(1,0,n,li-1,ri-1),tmp;res.f++;
        T.change(1,0,n,lj,lj,res);
        for(int j=lj+1;j<=rj;j++){
            if(ri==u){
                T.change(1,0,n,j,rj,res);
                break;
            }
            ri++;
            if(ri>=L)tmp=T.ask(1,0,n,ri-1,ri-1);tmp.f++;res=res+tmp;
            T.change(1,0,n,j,j,res);
        }
    }
    //第二类转移
    res=T.ask(1,0,n,L-1,u-1);res.f++;
    T.change(1,0,n,u+c[u],k-1,res);
    //第三类转移：  
    int ul=lower_bound(p+u,p+R+1,L)-p,ur=upper_bound(p+u,p+R+1,u)-p-1;
    for(int j=ul;j<=ur;j++){
        res=T.ask(1,0,n,p[j]-1,min(u,j-c[u]+1)-1);res.f++;
        T.change(1,0,n,j,j,res);
    }
    dfs(_r[u],u+1,R);
}
int main(){
    n=rd();for(int i=1;i<=n;i++) c[i]=rd(),d[i]=rd();
    p[1]=1;s.insert(d[1]);
    for(int i=2;i<=n;i++){
        p[i]=p[i-1];s.insert(d[i]);
        while(i-p[i]+1>(*s.begin())) s.erase(s.find(d[p[i]])),p[i]++;
    }
    T.build(1,0,n);
    T.change(1,0,n,0,0,m_p(0,1));
    for(int i=1;i<=n;i++){
        int tmp=top;
        while(top&&c[sta[top]]<c[i]) top--;
        if(top) _r[sta[top]]=i;
        if(tmp!=top)_l[i]=sta[top+1];
        sta[++top]=i;
    }
    dfs(sta[1],1,n);
    auto [f,g]=T.ask(1,0,n,n,n);
    if(!g)puts("NIE");
    else printf("%d %d\n",f,g);
    return 0;
}
```
