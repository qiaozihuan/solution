因为看见题目难度不一定升序，于是看都没看 B 果断开 C，然后因为 code golf 又去开 D，结果进入爱挑战状态倒闭了，故斩获最好笑成绩之 100 + 0 + 0 + 100 + 96 /hec

---

括号串转正负一串，做前缀和，你发现每次走边抵达的点一定是前缀和下在同一层的点。然后无论怎么走都是不可能跨过比当前点前缀和小的点的，合法括号串不可能有中间的点的前缀和低于两端的前缀和。

先考虑静态问题咋做。不在同一层就扔掉，在同一层如果中间前缀和的最小值违背要求一样扔掉。如果满足了上面的条件但是存在一个点没有出边，那也扔掉，没有出边的判定条件是其朝向的方向不存在前缀和下比这个点低的点。细节处可能需要讨论一下但这个是不难的不展开。

然后沟槽的，查询不保证 $x<y$，所以你要判相等，然后你还要判 $x>y$。想不到吧底下写 $l\le r$ 但是询问读入的是 $x,y$ 而不是 $l,r$，气笑了。

于是要维护的东西就是，一个区间乘 $-1$，然后查询区间前缀和最小值。

你考虑转而去维护前缀和数组，一步区间修改 $[l,r]$ 其实是对于 $x\in[l,r]$ 执行 $s_x\gets 2s_{l-1}-s_x$，然后对所有 $x>r$ 执行 $s_x\gets s_x-2(s_r-s_{l-1})$。

你发现这个其实就是维护一个线段树 2，于是做完了。这个题，如果你线段树 2 写的好的话就可以直接把线段树的代码复制过来了，但是我惊讶的发现我线段树 2 数组大小居然写的 `int tr[maxn<<4];` 这特喵谁敢用啊于是果断重写。

复杂度 $O(n\log n)$，细节有一大车。

```cpp
#include<bits/stdc++.h>
#define int long long
#define N 200005
using namespace std;
int a[N];
struct sgt{
    int k[N<<2],b[N<<2];
    int mn[N<<2],mx[N<<2];
    void pushup(int x){
        mn[x]=min(mn[x<<1],mn[x<<1|1]);
        mx[x]=max(mx[x<<1],mx[x<<1|1]);
    }
    void build(int x,int l,int r){
        k[x]=1,b[x]=0;
        if(l==r){
            mn[x]=a[l];
            mx[x]=a[l];
            return;
        }
        int mid=(l+r)>>1;
        build(x<<1,l,mid);
        build(x<<1|1,mid+1,r);
        pushup(x);
    }
    void givelz(int x,int kk,int bb){
        mx[x]=bb+kk*mx[x];
        mn[x]=bb+kk*mn[x];
        if(mx[x]<mn[x])swap(mx[x],mn[x]);
        k[x]*=kk;
        b[x]=kk*b[x]+bb;
    }
    void pushdown(int x){
        givelz(x<<1,k[x],b[x]);
        givelz(x<<1|1,k[x],b[x]);
        k[x]=1,b[x]=0;
    }
    int qry(int x,int l,int r,int L,int R){
        if(L<=l&&r<=R)return mn[x];
        int mid=(l+r)>>1;
        int mn=1e18;
        pushdown(x);
        if(L<=mid)mn=min(mn,qry(x<<1,l,mid,L,R));
        if(mid<R)mn=min(mn,qry(x<<1|1,mid+1,r,L,R));
        return mn;
    }
    void upd(int x,int l,int r,int L,int R,int op,int v){
        if(L<=l&&r<=R){
            givelz(x,op,v);
            return;
        }
        int mid=(l+r)>>1;
        pushdown(x);
        if(L<=mid)upd(x<<1,l,mid,L,R,op,v);
        if(mid<R)upd(x<<1|1,mid+1,r,L,R,op,v);
        pushup(x);
    }
}tr;
signed main(){
    int n,q;
    cin>>n>>q;
    string s;
    cin>>s;
    s=" "+s;
    for(int i=1;i<=n;i++)
    if(s[i]=='(')a[i]=1;
    else a[i]=-1;
    for(int i=1;i<=n;i++)
    a[i]+=a[i-1];
    tr.build(1,0,n);
    while(q--){
        int op,l,r;
        cin>>op>>l>>r;
        if(l>r)swap(l,r);
        if(op==1){
            int flc=tr.qry(1,0,n,l-1,l-1),fld=tr.qry(1,0,n,r,r);
            tr.upd(1,0,n,l,r,-1,2*flc);
            if(r!=n)
            tr.upd(1,0,n,r+1,n,1,2*(flc-fld));
        }else{
            if(l==r){
                cout<<"0\n";
                continue;
            }
            int flc=tr.qry(1,0,n,l-1,l-1),fld=tr.qry(1,0,n,l,l);
            int d1=min(flc,fld);
            int opl=fld-flc;
            int flc2=tr.qry(1,0,n,r-1,r-1),fld2=tr.qry(1,0,n,r,r);
            int d2=min(flc2,fld2);
            int opr=fld2-flc2;
            if(d1!=d2){
                cout<<"-1\n";
                continue;
            }
            int chk=tr.qry(1,0,n,l,r-1);
            if(chk<d1)cout<<"-1\n";
            else if(opl==-1&&tr.qry(1,0,n,0,l-1)>fld)cout<<"-1\n";
            else if(opr==1&&(r==n||tr.qry(1,0,n,r+1,n)>=fld2))cout<<"-1\n";
            else if(opl==opr)cout<<"2\n";
            else if(opl==1&&opr==-1)cout<<"1\n";
            else cout<<"3\n";
        }
    }
    return 0;
}
// 等到那海鸥的叫声终结了这个夏天
// 等到渐浓的落日溶进风淹没了地平线
//「一起出发吧」如果还能将这句话听见
// 啊... 那整个世界便就此闪烁起那些你的笑颜
// 就像那还来不及开放的鲁冰花般的光线
// 看吧 就是一切都消失不见 也忘不了你的脸
```
