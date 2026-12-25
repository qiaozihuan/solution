此片题解只会简要提及方法，其他的都是卡常。

先贪心，每次选取最远的边界。

寻找校验值时，为了通过测试，所有我们让 SPD 最大。

又发现校验值具有单调性。

于是每对次找边界分组，尝试二分。

然后因为每次都需要去重新计算，所以时间复杂度 $O(n^2\log^2n)$。

woc，这哪过得了啊！

想一想，貌似没有可优化的了啊！

但是，我们可以将二分换为倍增。

因为倍增只会答案有多少，增多少，所以每次寻找时间为 $(r-l+1)\log^2(r-l+1)$。

而不是二分的 $n\log n$，因为二分从 $n$ 开始分的。

每次只需要重新排序计算，所以时间复杂度 $O(n\log^2 n)$。

过不了。

将排序换成基数排序，$O(n\log n)$。

但这是 $90$ 分。

所以，卡常呗！

发现 `sort` 在 $10^3$ 以内跑的比基排优秀一些。

所以分类讨论排序。

加个 `register`。

过了。

[记录](https://www.luogu.com.cn/record/173829095)。

代码。
```cpp
#include<bits/stdc++.h>
using namespace std;
#define RE register
#define int long long
inline long long read(){
	RE long long x=0,f=1;RE char ch=getchar();
	while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}
	while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}
	return x*f;
}
int n,m,t;
int a[500010],p[500010];
int buc[256],b[500010];
inline void radix_sort(int a[],int l,int r){
	int radix=0;
	for(RE int i=1;i<=4;i++){
		memset(buc,0,sizeof buc);
		for(RE int j=l;j<=r;j++) buc[(a[j]>>radix)&255]++;
		for(RE int j=0;j<256;j++) buc[j]+=buc[j-1];
		for(RE int j=r;j>=l;j--) b[l+(buc[(a[j]>>radix)&255]--)-1]=a[j];
		for(RE int j=l;j<=r;j++) a[j]=b[j];
		radix+=8;
	}
}
inline int get(int l,int r){
	for(RE int i=l;i<=r;i++) p[i]=a[i];
	if(r-l+1<=1e3) sort(p+l,p+r+1);
	else radix_sort(p,l,r);
	RE int ans=0,mid=r-l+1>>1;
	for(RE int i=0;i<m && i<mid;i++) ans+=(p[l+i]-p[r-i])*(p[l+i]-p[r-i]);
	return ans;
}
inline void solve(){
	cin>>n>>m>>t;
	for(RE int i=1;i<=n;i++) a[i]=read();
	RE int l=1,r=1,ans=0;
	while(r<=n){
		RE int len=1;
		while(len)
			if(r+len<=n && get(l,r+len)<=t) r+=len,len*=2;
			else len/=2;
		l=++r,ans++;
	}
	printf("%lld\n",ans);
}
signed main() {
	RE int t;
	cin>>t;
	while(t--) solve();
	return 0;
}
```
