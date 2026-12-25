# 考虑 $m=2$ 怎么做

显然啊，我们直接枚举更改了哪个数，以及这个数变成了什么，然后再考虑 Bob 会怎么来应对。

比如说我们把 $a_{i,1}$ 改成了 $y$，那么 Bob 要么把 $a_{j,2}(j \neq i)$ 改成 $0$ 或者 $k$，要么把 $a_{i,2}$ 改成 $0$ 或者 $k$。仔细分讨一下，会得到下面的代码：

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
#define TIAO cout << fixed << setprecision(15)
using namespace std;
/*
by qqqaaazzz
*/
int n,m,k;
int a[2010][2010]; 
int final[2010];
int c[2010];

int D(int x){
	return max(x,k-x);
}
void play(){
	for (int t=1;t<=m/2;t++){
		int tot = 0,mx = 0,cmx = 0;
		for (int i=1;i<=n;i++){
			int qwq = (abs(a[i][t]-a[i][m-t+1]));
			int need = -qwq+D(a[i][t]);
			tot+=qwq;
			if(need>=mx)cmx=mx,mx=need;
			else if(need>=cmx)cmx=need;
		}
		for (int i=1;i<=n;i++){
			int qwq = (abs(a[i][t]-a[i][m-t+1]));
			int need = -qwq+D(a[i][t]);
			int ntot = tot-qwq;
			int nmx = (need==mx? cmx:mx);
			for (int y=0;y<=k;y++){//变成了 y
				int Q = abs(y-a[i][m-t+1]);
				final[t] = min(final[t],max(Q+nmx,max(k-y,y))+ntot);
			}
		}
	}
}

signed main()
{
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
		}
	}
	memset(final,0x3f,sizeof(final));
	int ans=0;
	play();
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m/2;j++){
			swap(a[i][j],a[i][m-j+1]);
		}
	}
	play();
	for (int i=1;i<=m/2;i++)ans+=final[i];
	cout<<ans;
	return 0;
}
```

咦？你会发现这个代码通过了所有 $k \leq 10$ 的测试点，剩下的全T了。

这说明，$m$ 更大的情况就是一堆 $m=2$ 拼起来的？

是的！！

为什么呢。



我们考虑两个对应的列，$t$ 和 $m-t+1$ 这两列，假设这两列现在的不对称度是 $S$。

令 $Q=\max(|a_{i,t}-a_{i,m-t+1}|)$，并令 $id$ 是一个让 $Q$ 取到最大的 $i$。

如果是 Alice 先把 $a_{i,t}$ 改成 $y$，那么就算 Bob 傻乎乎的把 $a_{i,m-t+1}$ 也改成 $y$，那么最终答案也会 $\geq S-Q$。

如果是 Bob 先把 $a_{i,t}$ 改成 $y$，那么 Alice 直接把 $a_{id,m-t+1}$ 改成 $a_{id,t}$，就能让答案 $\leq S-Q$。

所以不难发现，一组对应列里面后手占很大优势。所以肯定是 Alice 随便操作一列，然后 Bob 立刻操作对应列，如此循环。和一堆 $m=2$ 的问题是等价的。

# 优化

发现这个奇怪的式子在非最小值位置是无平台单谷函数，直接三分。

```cpp
#include <bits/stdc++.h>
#define int long long
#define FAST ios::sync_with_stdio(0);cin.tie(0);cout.tie(0)
using namespace std;
/*
by qqqaaazzz
*/
int n,m,k;
int a[2010][2010]; 
int final[2010];
int c[2010];
int D(int x){
	return max(x,k-x);
}
void play(){
	for (int t=1;t<=m/2;t++){
		int tot = 0,mx = 0,cmx = 0;
		for (int i=1;i<=n;i++){
			int qwq = (abs(a[i][t]-a[i][m-t+1]));
			int need = -qwq+D(a[i][t]);
			tot+=qwq;
			if(need>=mx)cmx=mx,mx=need;
			else if(need>=cmx)cmx=need;
		}
		for (int i=1;i<=n;i++){
			int qwq = (abs(a[i][t]-a[i][m-t+1]));
			int need = -qwq+D(a[i][t]);
			int ntot = tot-qwq;
			int nmx = (need==mx? cmx:mx);
			int T = 1e18;
			int l = 0,r = k,res=0;
			while(r-l+1>=3){
				int mid = (l+r)/2;
				if(max(nmx+(abs(mid-a[i][m-t+1])),max(k-mid,mid)) > max(nmx+(abs((mid+1)-a[i][m-t+1])),max(k-(mid+1),(mid+1)))){
					l = mid;
				}
				else r = mid;
			}
			for (int y=l;y<=r;y++){
				int Q = (abs(y-a[i][m-t+1]));
				T = min(T,Q+max(nmx,-Q+max(k-y,y)));
			}
			final[t]=min(final[t],T+ntot);
		}
	}
}
signed main()
{
	cin>>n>>m>>k;
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			cin>>a[i][j];
		}
	}
	memset(final,0x3f,sizeof(final));
	
	int ans=0;
	play();
	for (int i=1;i<=n;i++){
		for (int j=1;j<=m/2;j++){
			swap(a[i][j],a[i][m-j+1]);
		}
	}
	play();
	for (int i=1;i<=m/2;i++)ans+=final[i];
	cout<<ans;
	return 0;
}
```
