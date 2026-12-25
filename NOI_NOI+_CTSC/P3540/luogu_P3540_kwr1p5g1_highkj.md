# 前言
这道题有 [双倍经验](https://www.luogu.com.cn/problem/P1286)。
# 思路
首先我们可以发现对于最小的两个 $a_1$ 和 $a_2$ 一定是 $x_1+x_2$ 与 $x_1+x_3$ 注意这里的 $x$ 已经从小到大排序了，那么我们可以发现如果知道了 $x_2+x_3$ 等于 $a$ 中的谁就可以求出 $a_1,a_2,a_3$ 了。那么我们有通过观察发现每次可以将已经求出的数任意组合然后将他们的和从 $a$ 中删去，然后所剩的 $a$ 中最小的一定是 $x_1+x_{now}$ 这个 $now$ 表示现在确定到了 $now-1$，然后再用 $x_{now}$ 与前面的组合然后从 $a$ 中删去即可。

当不能在 $a$ 中找到 $x_{now}+x_i$ 时则说明 $x_2+x_3$ 不能为现在这个数，这个可以用一个 multiset 来维护，时间复杂度 $O(n^3\times \log(m))$，有人可能会问为什么是 $n^3$ 而不是 $n^2\times m$ 因为我们发现比 $x_2+x_3$ 小的最多有 $n-1$ 个，毕竟只有 $x_1+x_i$ 可能会比 $x_2+x_3$ 小。

注意：因为这道题要求 $x$ 都是正整数所以需要判断每一个求出来的数是否都 $>0$ 即可。
# 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define re register
#define il inline
#define PII pair<int,int>
#define rep(i,x,y) for(register int i=x;i<=y;++i)
#define rep1(i,x,y) for(register int i=x;i>=y;--i) 
#define x first
#define y second

il int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-') f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9') x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return x*f;
}
int n;
const int N=3e2+10;
multiset<int>s;
int a[44900];
int res;
int arr[N];
int ans[44900][N];
unordered_map<int,int>mp;
il void solve(){
	n=read();
	rep(i,1,n*(n-1)/2) a[i]=read();
	int m=n*(n-1)/2;
	sort(a+1,a+1+m);
	rep(i,3,n) {
		int k=a[i];
		if(mp.count(k)) continue;
		mp[k]=1;
		arr[1]=(a[1]+a[2]-k)/2;
		s.clear();
		if(arr[1]<=0) break;
		rep(j,3,m) s.insert(a[j]);
		s.erase(s.find(k));
		arr[2]=a[1]-arr[1];
		arr[3]=a[2]-arr[1];
		if(arr[2]<=0||arr[3]<=0) continue;
		int f=0;
		rep(k,4,n) {
			arr[k]=(*s.begin())-arr[1];
			if(arr[k]<=0) {
				f=1;
				break;
			}
			rep(l,1,k-1) {
				if(s.find(arr[l]+arr[k])==s.end()) {
					f=1;
					break;
				}
				s.erase(s.find(arr[l]+arr[k]));
			}
			if(f) break;
		}
		if(f) continue;
		res++;
		int idx=0;
		rep(j,1,n) ans[res][++idx]=arr[j];
	}
	printf("%d\n",res);
	rep(i,1,res) {
		rep(j,1,n) printf("%d ",ans[i][j]);
		puts("");
	}
	return ;
}
signed main(){
	solve();
	return 0;
}
```
