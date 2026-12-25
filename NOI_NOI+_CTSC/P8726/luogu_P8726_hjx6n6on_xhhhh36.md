[传送门](https://www.luogu.com.cn/problem/P8726)

设 $dp_i$ 表示从岛屿 $1$ 出发在岛屿 $i$ 停下所得到的最大 RP 值。根据题意可得到以下 dp 方程：
$$dp_i=\max_{1\le j<i}\left\lfloor\dfrac{dp_j}{2}\right\rfloor-F_j+T_iT_j$$

但是这样转移是 $O(n^2)$ 的，考虑使用李超线段树优化。设 $k=T_j$，$b=\left\lfloor\dfrac{dp_j}{2}\right\rfloor-F_j$，那么原 dp 方程可以看为：每次插入一条直线 $y=kx+b$，求 $x=T_i$ 时的 $y$ 最大值。这些就是李超线段树的基本操作，直接维护即可。 

upd：记得初始化为极小值，要不然过不了 hack。
# AC code
```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=5e5+5,maxn=2e4;
struct line{
	int k,b;
}z[N];
struct node{
	int l,r,mid,mx;
}t[maxn*4];
int n,cnt,tmp;
int gety(int id,int x){
	return z[id].k*x+z[id].b;
}
int cmp(int a,int b){
	if (a>b) return 1;
	if (a<b) return -1;
	return 0;
}
void build(int u,int l,int r){
	t[u].l=l;t[u].r=r;
	if (l==r) return ;
	int mid=t[u].mid=l+r>>1;
	build(u*2,l,mid);
	build(u*2+1,mid+1,r);
}
void update(int u,int id){
	int mxl=gety(t[u].mx,t[u].l),mxr=gety(t[u].mx,t[u].r);
	int nowl=gety(id,t[u].l),nowr=gety(id,t[u].r);
	if (~cmp(mxl,nowl)&&~cmp(mxr,nowr)) return ;
	if (cmp(mxl,nowl)==-1&&cmp(mxr,nowr)==-1){
		t[u].mx=id;return ;
	}
	int mx_mid=gety(t[u].mx,t[u].mid),now_mid=gety(id,t[u].mid);
	if (cmp(mx_mid,now_mid)==-1) swap(t[u].mx,id);
	if (cmp(z[t[u].mx].k,z[id].k)==1){
		update(u*2,id);
	} else {
		update(u*2+1,id);
	}
}
void query(int u,int x){
	int now=gety(t[u].mx,x);
	if (cmp(now,tmp)==1){
		tmp=now;
	}
	if (t[u].l==t[u].r) return ;
	if (x<=t[u].mid) query(u*2,x);
	else query(u*2+1,x);
}
void add_line(int k,int b){
	cnt++;
	z[cnt].k=k;
	z[cnt].b=b;
}
int tt[N],f[N],dp[N];
signed main(){
	ios::sync_with_stdio(0);
	build(1,0,maxn);z[0].b=INT_MIN;
	cin>>n;
	for (int i=1;i<=n;i++){
		cin>>tt[i];
	}
	for (int i=1;i<=n;i++){
		cin>>f[i];
	}
	dp[1]=0;add_line(tt[1],dp[1]/2-f[1]);
	update(1,cnt);
	for (int i=2;i<=n;i++){
		tmp=INT_MIN;query(1,tt[i]);
		dp[i]=tmp;
		add_line(tt[i],dp[i]/2-f[i]);
		update(1,cnt);
	}
	cout<<dp[n]<<endl;
	return 0;
}
```
