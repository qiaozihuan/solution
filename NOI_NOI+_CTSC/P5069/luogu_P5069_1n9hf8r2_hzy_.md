# [[Ynoi2015] 纵使日薄西山](https://www.luogu.com.cn/problem/P5069)

> 给出一个序列 $a$ ，你可以进行以下操作：
>
> * 选择最大的数 $a_i$ ，将 $a_{i-1},a_i,a_{i+1}$ 都 $-1$ 。（小于 $0$ 的数改为 $0$ ）。
>
> 每次修改会将 $a_x$ 的值改为 $y$ 。
>
> 求每次修改后，将所有数变为 $0$ 最小的操作次数。（询问之间互不影响）。
>
> $n\le 10^5$ 。

手玩后发现，对于一个数 $a_i$，如果它被选过，那么他一定被操作了 $a_i$ 次。因为它修改后，会将左右的点都减少。所以它还是比左右大。

* 所以问题就变成了找出会被操作的数的和。

* 考虑使用线段树维护。

考虑如何合并两个区间。

发现如果两个区间连接的端点有一个或两个没选，那么这两个区间是互相不影响的。

但是如果这两个区间连接的端点都选了，就没法直接合并。

所以考虑维护 $x_{0/1/2/3},l_{0/1/2/3},r_{0/1/2/3}$ 表示操作数的的和，左端点选没选，右端点选没选。

其中 $0$ 表示左右端点都要管， $1$ 表示不用管左端点，$2$ 表示不用管右端点，$3$ 表示都不用管。

分类讨论合并即可。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define endl '\n'
#define lc(n) n<<1
#define rc(n) n<<1|1 
using namespace std;
const int N=1e5+10;
struct p{ll a;bool l,r;}t[N<<2][4];//0表示左右都管，1表示左端点不管，2表示右端点不管，3表示都不管。
int a[N],n,m,x,y;
p operator +(const p &l,const p &r){return {l.a+r.a,l.l,r.r};}
void update(const int mid,const int n){
	if(t[lc(n)][0].r&&t[rc(n)][0].l){
		if(a[mid]>=a[mid+1])t[n][0]=t[lc(n)][0]+t[rc(n)][1];
		else t[n][0]=t[lc(n)][2]+t[rc(n)][0];
	}else t[n][0]=t[lc(n)][0]+t[rc(n)][0];
	if(t[lc(n)][1].r&&t[rc(n)][0].l){
		if(a[mid]>=a[mid+1])t[n][1]=t[lc(n)][1]+t[rc(n)][1];
		else t[n][1]=t[lc(n)][3]+t[rc(n)][0];
	}else t[n][1]=t[lc(n)][1]+t[rc(n)][0];
	if(t[lc(n)][0].r&&t[rc(n)][2].l){
		if(a[mid]>=a[mid+1])t[n][2]=t[lc(n)][0]+t[rc(n)][3];
		else t[n][2]=t[lc(n)][2]+t[rc(n)][2];
	}else t[n][2]=t[lc(n)][0]+t[rc(n)][2];
	if(t[lc(n)][1].r&&t[rc(n)][2].l){
		if(a[mid]>=a[mid+1])t[n][3]=t[lc(n)][1]+t[rc(n)][3];
		else t[n][3]=t[lc(n)][3]+t[rc(n)][2];
	}else t[n][3]=t[lc(n)][1]+t[rc(n)][2];
}
void build(const int l,const int r,const int n){
	if(l==r){t[n][0]={a[l],1,1};return;}
	int mid=l+r>>1;
	build(l,mid,lc(n));
	build(mid+1,r,rc(n));
	update(mid,n);
}
void turn(const int l,const int r,const int n,const int x){
	if(l==r){t[n][0]={a[l],1,1};return;}
	int mid=l+r>>1;
	if(x<=mid)turn(l,mid,lc(n),x);
	else turn(mid+1,r,rc(n),x);
	update(mid,n);
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++)cin>>a[i];
	build(1,n,1);
	cin>>m;
	while(m--){
		cin>>x>>y;
		a[x]=y;
		turn(1,n,1,x);
		cout<<t[1][0].a<<endl; 
	}
}
