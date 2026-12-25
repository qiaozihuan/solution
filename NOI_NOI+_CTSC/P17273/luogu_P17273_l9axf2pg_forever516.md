被场切了，怎么这么难？？？
# 题意
题目清晰，不再赘述。

# 做法
首先显然整个序列可以简化为左右两个端点（可以理解为两个端点移动过程中不断合并中途的点），设为 $x,y$，钦定 $x<y$，考虑到难以构造一种固定策略使得有解，那么题目应该是通过判断两个点间是否满足一些性质，从而得出答案。

定义一个点的山峰是它一直 ``max`` 操作得到的点的编号，山谷是一直取 ``min`` 得到的点的编号。

如果一个点可以到达另一个点，我们视作连了一条有向边。**设联通块表示一个内向基环树**。

此时题目可以简化为是否可以通过若干次操作，将 $x,y$ 移动到同一个联通块内部。

考虑一种简单情况，如果 $x$ 的山峰和山谷在同一个联通块，显然 $x$ 无论如何都出不去，必须是 $y$ 进来找 $x$。如果 $y$ 也满足山峰和山谷在同一个联通块，且二者联通块还不同，显然无解。

如果两个点都不满足山峰和山谷在同一个联通块，而峰谷交替，一个点的山峰和山谷至多相差一个连通块。显然两个点山峰和山谷中最大值所属联通块和最小值所属联通块之差一定不可以超过二，否则中间一定有无关联通块，导致双方都无法通过。然后就分讨这个差值。

如果差值恰好为一，显然有解，两个点肯定有一个共同可进入的联通块。

如果差值为二，这个是最难的情况。最后肯定要两个点在中间那个联通块汇合。然而在去往中间那个联通块途中，有可能两个点一个需要 ``max``，另一个需要 ``min``，这个非常麻烦，下面假设 $x$ 取 ``max`` 操作来靠近中间块，$y$ 取 ``min`` 操作靠近中间块，且 $x$ 所需操作数更小。

考虑先让 $x$ 到达中间块，此时 $y$ 肯定远离了中间块，但是只要 $y$ 没有到别的联通块去，就一定可以通过不断 ``min`` 抢救回来。反过来一样。

唯一的问题就是，当 $x$ 到达中间块时，$y$ 用同样的步数到了另一个联通块，显然这个不行（根据联通块性质，此时 $y$ 出不去了）。


感觉讲的好烂，需要配合代码食用（传统题目版本）。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define F(i,a,b) for(int i=(a);i<=(b);i++)
#define DF(i,a,b) for(int i=(a);i>=(b);i--)
const int N=2e5+10;
int n,Q,p[N],pos[N],up[N],dn[N],bel[N],du[N],dd[N],key[N],ct,cnt=1;
bool pk[N],vl[N];
bool solve(int x,int y){
    int a=bel[up[x]],b=bel[dn[x]],c=bel[up[y]],d=bel[dn[y]],mx=max({a,b,c,d}),mi=min({a,b,c,d}),go=0;
    if(a==b)go=a;
    if(c==d){
        if(go&&go!=c)return 0;
        go=c;
    }
    if(mx-mi>2)return 0;
    if(!go){
        if(mx-mi<=1)return 1;
        go=mi+1;
    }
    int th=0,th2=1e9,tl=0,tl2=1e9;
    for(int z:{x,y}){
        int u=bel[up[z]],v=bel[dn[z]];
        if(u==v)continue;
        if(u==go){
            th=max(th,du[z]);
            tl2=min(tl2,dd[z]);
        }
        else if(v==go){
            tl=max(tl,dd[z]);
            th2=min(th2,du[z]);
        }
        else return 0;
    }
    return th<th2||tl<tl2;
}
signed main(){
    ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
    cin>>n>>Q;
    F(i,0,n-1)cin>>p[i],pos[p[i]]=i;
    pk[0]=(p[0]>p[1]),vl[0]=(p[0]<p[1]),pk[n-1]=(p[n-1]>p[n-2]),vl[n-1]=(p[n-1]<p[n-2]);
    F(i,1,n-2)pk[i]=(p[i]>p[i-1]&&p[i]>p[i+1]),vl[i]=(p[i]<p[i-1]&&p[i]<p[i+1]);
    DF(v,n-1,0){
        int i=pos[v];
        if(pk[i])up[i]=i;
        else if(i==0)up[i]=up[1];
        else if(i==n-1)up[i]=up[n-2];
        else{
            int j=(p[i+1]>p[i-1]?i+1:i-1);
            up[i]=up[j];
        }
    }
    F(v,0,n-1){
        int i=pos[v];
        if(vl[i])dn[i]=i;
        else if(i==0)dn[i]=dn[1];
        else if(i==n-1)dn[i]=dn[n-2];
        else{
            int j=(p[i+1]<p[i-1]?i+1:i-1);
            dn[i]=dn[j];
        }
    }
    F(i,0,n-1)if(pk[i]||vl[i])key[++ct]=i;
    F(i,1,ct){
        int x=key[i];bel[x]=cnt;
        if(i+1<=ct){
            int y=key[i+1];
            if(max(up[x],dn[x])<min(up[y],dn[y]))++cnt;
        }
    }
    F(i,0,n-1)du[i]=abs(i-up[i]),dd[i]=abs(i-dn[i]);
    for(int k,fi,ls;Q--;){
        cin>>k>>fi,ls=fi,k--;
        while(k--)cin>>ls;
        cout<<solve(fi,ls);
    }
    return 0;
}
```
