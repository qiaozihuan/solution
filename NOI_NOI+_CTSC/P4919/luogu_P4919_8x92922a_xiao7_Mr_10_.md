简单题。

注意到左端点固定的情况下，只需要考虑 $x=a_r$ 这种颜色的计入。设颜色 $x$ 个数为 $col_x$，某个颜色在区间 $[l,r]$ 出现次数为 $cnt(l,r,x)$，原条件等价：

$$|2cnt(l,r,x) - col_x| \le K$$

对这个东西拆分，可以得到 $col_x$ 的取值范围，对应原序列的一段区间 $[L,R]$。这是当右端点为 $r$ 时颜色 $a_r$ 合法的左端点取值区间，得到这些区间做扫描线处理即可。

处理这些区间可以开 vector 维护每个值出现的位置，然后扫描线的时候撤销上次贡献，时间复杂度 $O(n \log n)$。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define ull unsigned long long
#define ll __int128
#define mkp make_pair
mt19937_64 rnd(time(0));
const int N=1e6+5;
struct Point{
	int l,r;
}b[N],d[N];
int n,m,K,a[N],maxn=1e6,l,r,nf[N],col[N];
vector <int> pos[N];
struct ques{
	int l,id;
};vector <ques> wt[N];int c[N];
void add(int x,int y){
	for(;x<=n;x+=x&(-x))c[x]+=y;
}
void change(int l,int r,int k){
	add(l,k),add(r+1,-k);
}int ans[N];
int calc(int x){
	int ans = 0;
	for(;x;x-=x&(-x))ans+=c[x];
	return ans;
}
signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	ios::sync_with_stdio(false);
	cin.tie(0),cout.tie(0);
	cin >> n >> m >> K;
	for(int i = 1;i <= n;i++){
		cin >> a[i];col[a[i]]++;
		pos[a[i]].push_back(i);
	}
	for(int i = 1;i <= n;i++){
		int x=a[i],L=max(1,(col[x]-K+1)/2),R=(col[x]+K)/2;
		nf[x]++;
		if(L>R||nf[x]<L)continue;
		int l=1,r=pos[x][nf[x]-L];
		if(nf[x]>R)l=pos[x][nf[x]-R-1]+1;
		b[i]=(Point){l,r};
	}
	for(int i = 1,l,r;i <= m;i++){
		cin >> l >> r;
		wt[r].push_back((ques){l,i});
	}
	for(int i = 1;i <= n;i++){
		if(d[a[i]].l)change(d[a[i]].l,d[a[i]].r,-1);
		if(b[i].l)change(b[i].l,b[i].r,1),d[a[i]]=b[i];
		for(auto it:wt[i])ans[it.id]=calc(it.l);
	}
	for(int i= 1;i <= m;i++)cout << ans[i] << "\n";
	return 0;
}
/*
|2cnt(l,r,x)-col[x]|<=K
分类讨论。
cnt(l,r,x)<=(K+col[x])/2
(col[x]-K)/2<=cnt(l,r,x)
所以这是一个解方程题，具有单调性
处理一下a[r]颜色作为魔法颜色的出现区间,左端点范围可解(理论倍增即可)
然后宝宝扫描线。
哦，空间不够，开个vector存一下更简单 
*/
```
