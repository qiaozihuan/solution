考虑相邻的 $c$ 的影响：
- $c_{i-1}<c_{i}$，$a_{i-k}=c_{i-1}$
- $c_{i-1}>c_{i}$，$a_{i}=c_{i}$

其他位置只要满足 $\le 10^9$ 的上限即可。\
会发现可以确定一些点：
接下来考虑每个点（非确认）的最小可能值 $d_i$，把 $d$ 极大连续段划分。\
满足 $a_i\ge d_i$，发现对于每块可以独立处理，块内只要满足不存在 $\ge k$ 连续段不出现最小值即可。\
这是由于跨边界的窗口一定被前面的确定元素满足条件，因为更大的 $c_i$ 对区间有更强的限制条件，所以不存在跨边界的窗口，但是窗口限制比 $d$ 的限制更高。\
考虑对于每段元素 dp，设其长 $n$，最小值 $c$。\
设 $f_i$ 表示长 $i$ 的段方案数。\
设 $w=10^9-c$，$p=w+1$。\
$i<k$ 时，显然 $f_i=w^i$。\
$i=k$ 时，$f_k=w^k-p^k$。\
$i>k$ 时，$f_i=pf_{i-1}-w^kf_{i-k-1}$。\
因为容斥，在上次后面加上任意数，只可能出现长度为 $k$ 的连续段不出现最小值，减掉这种方案即可。\
答案即为每段乘积。
```cpp
#include<bits/stdc++.h>
#define mid ((l+r)/2)
using namespace std;
const int N=1e5+50,inf=1e9+50,mod=1e9+7;
int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=1ll*res*x%mod;
		x=1ll*x*x%mod,y/=2;
	}
	return res;
}
int t[N*4];
void chkmax(int x,int y,int L,int R,int l,int r){
	if(l>R||L>r)return;
	if(L<=l&&r<=R){
		return (void)(t[x]=max(t[x],y));
	}
	chkmax(x*2,y,L,R,l,mid);
	chkmax(x*2+1,y,L,R,mid+1,r);
}
int qrymax(int x,int y,int l,int r){
	if(l==r)return t[x];
	if(y<=mid)return max(t[x],qrymax(x*2,y,l,mid));
	return max(t[x],qrymax(x*2+1,y,mid+1,r));
}
int solve(int n,int k,int c){//长度为 n,最小值为 c，不存在超过 k 长度的连续段不存在最小值
	int w=1e9-c,p=w+1,ww=qpow(w,k);
	vector<int>f(n+1);
	f[0]=1;
	for(int i=1;i<=min(n,k);i++){
		f[i]=1ll*f[i-1]*p%mod;
	}
	if(k<=n)f[k]=(f[k]-ww+mod)%mod;
	for(int i=k+1;i<=n;i++){
		f[i]=(1ll*p*f[i-1]%mod-1ll*ww*f[i-k-1]%mod+mod)%mod;
	}
	return f[n];
}
int n,k;
int c[N],d[N];
bool cut[N];
int ans=1;
int main(){
	scanf("%d%d",&n,&k);
	for(int i=k;i<=n;i++){
		scanf("%d",&c[i]);
		chkmax(1,c[i],i-k+1,i,1,n);
		if(i==k)continue;
		if(c[i]>c[i-1])cut[i-k]=true;
		if(c[i]<c[i-1])cut[i]=true;
	}
	for(int i=1;i<=n;i++){
		d[i]=qrymax(1,i,1,n);
	}
	for(int i=1;i<=n;i++){
		if(cut[i])continue;
		int j=i;
		while(j<n&&!cut[j+1]&&d[j+1]==d[i])j++;
		ans=1ll*ans*solve(j-i+1,k,d[i])%mod;
		i=j;
	}
	printf("%d",ans);
}
```
