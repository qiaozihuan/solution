~~这题感觉真没工单里说的那么难。~~
## 形式化题意
给定一个长度为 $n$ 的环形数组，初始位于位置 $1$。

你需要按照数值从小到大的顺序取出所有数，相同数值的数可以任意顺序取出。每次可以顺时针或逆时针移动一格，代价为 $1$；取数不消耗代价，也不改变其他位置之间的距离。

求取出所有数所需的最小移动总代价。
## 思路
一个经典的思路是断环成链，我们先考虑如果把环变成序列怎么求解。

从小到大分层选是显然的（题目已经要求了），问题在于怎么确定取同一个数的顺序。可以发现有一个贪心：一定是从最左取到最右或者从最右取到最左，折返一定不优（证明是显然的：先走一定不优于后走）。

因此我们维护 $f_{i,0/1}$ 表示已经选完 $1 \sim i$，现在在最左端/最右端的最小代价即可。

回到环上，唯一的不同就是没有最左端和最右端，但是不折返的贪心是不变的，我们设 $f_{i,j}$ 表示选完 $1 \sim i$，最后位于 $j$ 的最小代价，转移方程为：

$$
\begin{aligned}
f_{i,j}
=\min_{\substack{p\\a_p=i-1}}
\Bigg\{&
f_{i-1,p}
+\min\Bigl(
\operatorname{dis}\bigl(p,\operatorname{pre}_i(j)\bigr),
n-\operatorname{dis}\bigl(p,\operatorname{pre}_i(j)\bigr)
\Bigr)
+\operatorname{dis}\bigl(j,\operatorname{pre}_i(j)\bigr),
\\
&
f_{i-1,p}
+\min\Bigl(
\operatorname{dis}\bigl(p,\operatorname{nxt}_i(j)\bigr),
n-\operatorname{dis}\bigl(p,\operatorname{nxt}_i(j)\bigr)
\Bigr)
+\operatorname{dis}\bigl(\operatorname{nxt}_i(j),j\bigr)
\Bigg\}.
\end{aligned}
$$

其中 $\operatorname{pre}_i(j)$ 是 $j$ 前面第一个 $a_k=i$ 的 $k$, $\operatorname{nxt}_i(j)$ 是后面第一个，$dis(x,y)$ 指顺时针从 $x$ 到 $y$ 的距离。

维护这种形式：$f_{i-1,p} + dis(p,k)$，是简单的，但是由于本题是环形，因此要把 $[k+1,n]$ 和 $[1，k-1]$ 分开考虑，这一部分可以用维护前后缀最值，加上二分，复杂度 $O(n \log n)$。
## 代码

```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define pii pair<int,int> 
#define db double
#define mid ((l+r)>>1)
#define ls (p<<1)
#define rs ((p<<1)|1)
#define lson ls,l,mid
#define rson rs,mid+1,r
const int N=1e6+5;const ll inf=1e18;
ll a[N],b[N],n;
vector<ll> pos[N],f[N],g[N];
struct subaru{
	ll v1,v2;
	subaru operator+(const subaru &x)const{return {min(v1,x.v1),min(v2,x.v2)};}
}tr[N<<2];
subaru pre[N],suf[N];
void build(int i){
    pre[0]={inf,inf},suf[pos[i].size()+1]={inf,inf};
    for(int j=1;j<=pos[i].size();j++) pre[j]=pre[j-1]+subaru{f[i][j-1]-pos[i][j-1],f[i][j-1]+pos[i][j-1]};
    for(int j=pos[i].size();j;j--) suf[j]=suf[j+1]+subaru{f[i][j-1]-pos[i][j-1],f[i][j-1]+pos[i][j-1]};
}
int len(int l,int r){return (r-l+n)%n;}
void solve(int i){
    if(pos[i].size()==1) f[i][0]=g[i][0];
    else if(pos[i].size()==2){
        f[i][0]=g[i][1]+min(len(pos[i][0],pos[i][1]),len(pos[i][1],pos[i][0])),
        f[i][1]=g[i][0]+min(len(pos[i][0],pos[i][1]),len(pos[i][1],pos[i][0]));
    }
	else{
        for(int j=0;j<pos[i].size();j++){
            int L=(j+pos[i].size()-1)%pos[i].size(),R=(j+1)%pos[i].size();
            f[i][j]=min(g[i][L]+len(pos[i][j],pos[i][L]),g[i][R]+len(pos[i][R],pos[i][j]));
        }
    }
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) {cin>>a[i];b[i]=a[i];}
	sort(b+1,b+n+1);int l=unique(b+1,b+n+1)-b-1;
	for(int i=1;i<=n;i++){
		a[i]=lower_bound(b+1,b+l+1,a[i])-b;
		pos[a[i]].push_back(i-1);
	}
	for(int i=1;i<=l;i++) 
        f[i].resize(pos[i].size()),g[i].resize(pos[i].size());
	for(int i=0;i<pos[1].size();i++)
		g[1][i]=min(len(0,pos[1][i]),len(pos[1][i],0));
	solve(1),build(1);
	for(int i=2;i<=l;i++){
		for(int j=0;j<pos[i].size();j++){
			int p=lower_bound(pos[i-1].begin(),pos[i-1].end(),pos[i][j])-pos[i-1].begin();
			subaru t1=pre[p],t2=suf[p+1];
			g[i][j]=pos[i][j]+t1.v1;
			g[i][j]=min(g[i][j],t1.v2+n-pos[i][j]);
			g[i][j]=min(g[i][j],pos[i][j]+t2.v1+n);
			g[i][j]=min(g[i][j],t2.v2-pos[i][j]);
		}
        solve(i),build(i);
	}
	ll ans=inf;for(int i=0;i<pos[l].size();i++) ans=min(ans,f[l][i]);
	cout<<ans;
	return 0;
}
