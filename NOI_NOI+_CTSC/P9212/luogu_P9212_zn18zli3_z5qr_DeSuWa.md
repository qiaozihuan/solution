upd 2025.5.26：修正了一些笔误。

前言：刚学根号分治不久，想打点题，见标题进。

思路：

先简记 $a_i=A$，考虑当 $A$ 满足什么条件时 $(A+x) \bmod m < (A+y) \bmod m$。

根据 $x,y$ 的大小关系分类讨论（对 $m$ 取模意义下）：

- $x=y$，此时左右两边必定相等，没有符合的 $A$。

- $x<y$，则 $A+x$ 和 $A+y$ 都不取模，即 $A+y \le m-1$，或者都取模，即 $A+x \ge m$，则 $A \in [0,m-y-1] \cup[m-x,m-1]$（模 $m$ 意义下）。

- $x>y$，则 $A+x$ 取模，$A+y$ 不取模，即 $A+x \ge m$ 且 $A+y \le m-1$，则 $A \in [m-x,m-y-1]$（同上）。

对于 $i \in [l,r]$ 的限制，观察到这种询问可以差分，那么将询问离线并拆成 $[1,r]$ 上的答案减去 $[1,l-1]$ 的答案。那么就可以顺序遍历并将 $a_i$ 丢进数据结构中维护。

考虑对于单个查询 $l \le a_x \ \bmod m \le r$ 的询问该怎么维护。

根号分治，考虑两种暴力：

- $m \le \sqrt n$，维护一个数组 $cnt_{m,p}$ 记录 $a_x \bmod m=p$ 的个数。修改时暴力枚举模数，查询时暴力枚举 $l \le i \le r$ 累加 $cnt_{m,i}$。修改 $O(\sqrt n)$，查询 $O(\sqrt n)$。

- $m > \sqrt n$，发现我们需要查询的东西可以在值域上拆成不多于 $O(\sqrt n)$ 个区间。考虑值域分块，我们维护块内的前缀和与每个块内和的前缀和。修改时暴力更新，查询时枚举值域区间并用分块求出元素落在值域内的个数。修改 $O(\sqrt n + \frac n{\sqrt n})=O(\sqrt n)$，查询最大 $O(\sqrt n)$。

然后这道题就愉快的做完了。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5,Q=5e5+5,B=400+5;
struct node{
	int l,r,m,id,s;
    //查询 l <= a_i % m <= r 的个数
    //id:询问编号 s:+/-
};
vector<node> qry[N];
int n,q,ans[Q];
int b=340;
int a[N];
int cnt[B][B];//cnt[m][p]:a_i % m == p 的个数 
int sum[B][B],sum_pre[B],len;//值域分块
//sum[i][j]:以每 b 个数为值域分块，第 i 块值域中 1~j 的前缀和
//sum_pre[i] 前 i 个块的前缀和 
int L[B],R[B],pos[N];
void modify(int x,int v){
    int p=pos[x],id=x-p*b+b;
    for(int i=id;i<=b-1;i++)
        sum[p][i]+=v;
    for(int i=p;i<=len;i++)
    	sum_pre[i]+=v;
}
int query(int m,int L,int R){//查询 L <= a_i % m <= R 的个数 
    int res=0;
    for(int i=0;i<=1e5;i+=m){
        int l=max(0,i+L-1),r=min(i+R,(int)1e5);
        if(l>1e5)break;
		int p=pos[l],q=pos[r];
        int idl=l-p*b+b,idr=r-q*b+b;
        if(p==q)res+=sum[p][idr]-sum[p][idl];
		else res+=sum_pre[q-1]+sum[q][idr]-sum_pre[p-1]-sum[p][idl];
    }
    return res;
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);cout.tie(0);
	cin>>n>>q;
	for(int i=1;i<=n;i++)
		cin>>a[i];
	for(int i=1;i<=q;i++){
		int l,r,x,y,m;
		cin>>l>>r>>x>>y>>m;
		x%=m;y%=m;
		if(x<y){//a <= m-y-1 or a >= m-x
			qry[r].push_back({0,m-y-1,m,i,1});
			qry[r].push_back({m-x,m-1,m,i,1});
            if(l==1)continue;
			qry[l-1].push_back({0,m-y-1,m,i,-1});
			qry[l-1].push_back({m-x,m-1,m,i,-1});
		}else if(x>y){//m-x <= a <= m-y-1
			qry[r].push_back({m-x,m-y-1,m,i,1});
            if(l==1)continue;
			qry[l-1].push_back({m-x,m-y-1,m,i,-1});
		}
	}
    len=1;
    while(true){
        L[len]=(len-1)*b;
        R[len]=len*b-1;
        if(R[len]>1e5)R[len]=1e5;
        for(int j=L[len];j<=R[len];j++)
            pos[j]=len;
        if(R[len]==1e5)break;
        len++;
    }
	for(int i=1;i<=n;i++){
		for(int j=1;j<=b;j++)
            cnt[j][a[i]%j]++;
        modify(a[i],1);
        for(auto Qry:qry[i]){
            if(Qry.m<b){//m <= b
                int Ans=0;
                for(int j=Qry.l;j<=Qry.r;j++)
                    Ans+=cnt[Qry.m][j];
                ans[Qry.id]+=Ans*Qry.s;
            }else{
                ans[Qry.id]+=query(Qry.m,Qry.l,Qry.r)*Qry.s;
            }
        }
	}
    for(int i=1;i<=q;i++)
        cout<<ans[i]<<'\n';
	return 0;
}
```
