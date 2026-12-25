来一发按照最大值分治的做法。

考虑答案跨过这个最大值的位置 $mid$ 时，那他的区间长度就确定下来了，就等于 $a_{mid}$。接下来套路的考虑枚举长度较小的一边，根据区间长度可以直接计算出另一个端点，判断一下范围即可。

接下来考虑如何快速判断一个区间是否合法？简单，预处理出一个 $lst$ 数组记录某个值上一次出现的位置。则当前区间 $[l,r]$ 合法当且仅当 $lst_l$ 到 $lst_r$ 都小于 $l$，即区间内的数都没有重复出现。容易发现这也是一个 $\max$ 问题，直接上 st 表就好。

分治时求最大值位置也是一个 st 表，总体复杂度为 $O(n\log n)$，很好写，跑起来也挺快。


```cpp
bool M1;
#include<bits/stdc++.h>
#define look_memory cerr<<abs(&M2-&M1)/1024.0/1024<<'\n'
//#define int long long
//#define double long double
#define ll long long
#define db double
#define pb push_back
#define pii pair<int,int>
#define mkp make_pair
#define fr first
#define sc second
using namespace std;
template<typename T> void ckmin(T &x,T y){x=min(x,y);}
template<typename T> void ckmax(T &x,T y){x=max(x,y);}
const int N=1000005;
const int inf=1e9;
const int mod=1000000007;
int n;
int a[N],lst[N];
int lg2[N];
pii f[N][23];
int g[N][23];
pii qryf(int l,int r){
	int k=lg2[r-l+1];
	return max(f[l][k],f[r-(1<<k)+1][k]);
}
int qryg(int l,int r){
	int k=lg2[r-l+1];
	return max(g[l][k],g[r-(1<<k)+1][k]);
}
int ans;
void solve(int l,int r){
	if(l>r) return;
	if(l==r){
		if(a[l]==1) ans++;
		return;
	}
	int mid=qryf(l,r).sc;
	if(mid-l<=r-mid){
		for(int i=l,j;i<=mid;i++){
			j=mid+a[mid]-(mid-i+1);
			if(j<mid||j>r) continue;
			int mx=qryg(i,j);
			if(mx<i) ans++;
		}
	}else{
		for(int i=mid,j;i<=r;i++){
			j=mid-(a[mid]-(i-mid+1));
			if(j>mid||j<l) continue;
			int mx=qryg(j,i);
			if(mx<j) ans++;
		}
	}
	solve(l,mid-1);
	solve(mid+1,r);
}
bool M2;
signed main(){
	look_memory;
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		f[i][0]=mkp(a[i],i);
		g[i][0]=lst[a[i]];
		lst[a[i]]=i;
	}
	for(int i=2;i<=n;i++) lg2[i]=lg2[i>>1]+1;
	for(int j=1;j<=21;j++)
		for(int i=1;i+(1<<j)-1<=n;i++)
			f[i][j]=max(f[i][j-1],f[i+(1<<(j-1))][j-1]),g[i][j]=max(g[i][j-1],g[i+(1<<(j-1))][j-1]);
	solve(1,n);
	cout<<ans;
	return 0;
}

```
可以顺手切一下 [P4755 Beautiful Pair](https://www.luogu.com.cn/problem/P4755)，分治部分的思路几乎一样。
