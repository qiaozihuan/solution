难题。

写篇题解回顾一下。

## 思路

我们考虑到，假设设 $d$ 为整个序列的差分数组，则 $d_i=A_{i}-A_{i-1}\quad i\in [2,n]$。

所以操作一相当于，将所有 $i\in [l,r]$ 的 $d_i$ 取相反数。

在操作二中，如果 $k=0$ 则很好想到答案为 $1$，如果 $k>1$ 或者 $l=r$，那么答案为 $2$，一种是全部大于 $A_i$，一种是全部小于 $A_i$。

当 $k=1$ 时，易想到这是一个 dp，则我们设 $f_{i,j}$ 表示到第 $i$ 个位置，当 $B_i=A_i+1$ 时，$j=0$；当 $B_i=A_i-1$ 时，$j=1$，则有以下方程式：

$$\begin{cases}
f_{i,0}=f_{i-1,0}+[d_i=-1]\times f_{i-1,1}\\
f_{i,1}=[d_i=1]\times f_{i-1,0}+f_{i-1,1}\\
\end{cases}$$

但是，看到数据范围：

>$1\le n\le 10^{12}$

再观察一下式子，发现转移相当于以下形式：

$$
\left(\left.\begin{aligned}
f_{i,0}\quad f_{i,1}
\end{aligned}\right.\right)
=
\left(\left.\begin{aligned}
f_{i-1,0}\quad f_{i-1,1}
\end{aligned}\right.\right)
\left(\left.\begin{aligned}
1\quad [d_i=1]\\
[d_i=-1]\quad 1
\end{aligned}\right.\right)
$$

这不就可以矩阵乘法了吗？

当 $d_i=1$ 时，矩阵为：

$$
\left(\left.\begin{aligned}
1\quad 1\\
0\quad1
\end{aligned}\right.\right)
$$

当 $d_i=-1$ 时，矩阵为：

$$
\left(\left.\begin{aligned}
1\quad 0\\
1\quad1
\end{aligned}\right.\right)
$$

则区间中所有 $d_i$ 取反，相当于区间内所有 $d_i$ 对应的矩阵转置。

于是，区间操作考虑线段树，因为矩阵乘法满足结合律，所以维护区间内的矩阵乘积，左右儿子合并时相当于矩阵相乘。

每次查询操作时，用初始矩阵 $(1\quad 1)$ 乘上查询出区间 $[l,r]$ 之间的矩阵乘积，因为是 $1\times 2$ 的矩阵乘 $2\times 2$ 的矩阵，最终矩阵为 $1\times 2$，则答案为这两个元素的和。

线段树我使用了标记永久化，防止每次 pushdown 新建节点空间爆掉。

因为是差分数组，需要查询 $[l+1,r]$ 的答案。

## 代码

```cpp
#include <bits/stdc++.h>
#define ll long long
using namespace std;
const int mod=19990721;
ll n,lastans;
int m,tot,rt;
struct matrix{
    int x,y,a[2][2];
    void clr(){memset(a,0,sizeof(a));x=y=0;}
    void init(){a[0][0]=a[0][1]=a[1][1]=1;x=y=2;}
    void create(){a[0][0]=a[0][1]=1;x=1;y=2;}
    void upd(){swap(a[0][0],a[1][1]);swap(a[0][1],a[1][0]);}
    matrix operator*(const matrix &t){
        matrix res;res.clr();
        res.x=x;res.y=t.y;
        for(int i=0;i<res.x;i++)
            for(int j=0;j<res.y;j++)
                for(int k=0;k<y;k++)
                    res.a[i][j]=(res.a[i][j]+1ll*a[i][k]*t.a[k][j]%mod)%mod;
        return res;
    }
};
matrix identity(int l,int r){
    matrix t;
	t.clr();
	t.init();
	t.a[0][1]=(r-l+1)%mod;
	return t;
}
struct tree{
    bool f;
    int ls,rs;
    matrix x;
}d[20000005];
int newnode(ll l,ll r){
    ++tot;
    d[tot].f=0;
    d[tot].ls=d[tot].rs=0;
    d[tot].x=identity(l,r);
    return tot;
}
matrix getmat(ll l,ll r,int p){
    return !p?identity(l,r):d[p].x;
}
void update(ll l,ll r,ll ql,ll qr,int &p){
	if(!p)p=newnode(l,r);
    if(ql<=l&&r<=qr){
        d[p].x.upd();
        d[p].f^=1;
        return;
    }
    ll mid=(l+r)>>1;
    if(ql<=mid)update(l,mid,ql,qr,d[p].ls);
    if(mid<qr)update(mid+1,r,ql,qr,d[p].rs);
    d[p].x=getmat(l,mid,d[p].ls)*getmat(mid+1,r,d[p].rs);
    if(d[p].f)d[p].x.upd();
}
matrix query(ll l,ll r,ll ql,ll qr,int p){
    if(!p)return identity(max(ql,l),min(qr,r));
    if(ql<=l&&r<=qr)return d[p].x;
    ll mid=(l+r)>>1;
    matrix res;
    if(qr<=mid)res=query(l,mid,ql,qr,d[p].ls);
    else if(mid<ql)res=query(mid+1,r,ql,qr,d[p].rs);
    else res=query(l,mid,ql,qr,d[p].ls)*query(mid+1,r,ql,qr,d[p].rs);
    if(d[p].f)res.upd();
    return res;
}
int main(){
    ios::sync_with_stdio(0);cin.tie(0);
    cin>>n>>m;
    matrix ans;ans.clr();ans.create();
    rt=newnode(2,n);
    while(m--){
        int opt;cin>>opt;
        if(opt==0){
            ll l,r;cin>>l>>r;
            l=(l+lastans)%n+2;
            r=(r+lastans)%n+2;
            if(l>r)swap(l,r);
            update(2,n,l,r,rt);
        }
        else{
            ll l,r,k;cin>>l>>r>>k;
            if(k==0){
				lastans=1;
				cout<<"1\n";
				continue;
			}
            if(k>1||l==r){
				lastans=2;
				cout<<"2\n";
				continue;
			}
            l=(l+lastans)%n+1;
            r=(r+lastans)%n+1;
            if(l>r)swap(l,r);
            matrix u=query(2,n,l+1,r,rt);
            matrix res=ans*u;
            lastans=(res.a[0][0]+res.a[0][1])%mod;
            cout<<lastans<<"\n";
        }
    }
    return 0;
}
```

##### 完结撒花。
