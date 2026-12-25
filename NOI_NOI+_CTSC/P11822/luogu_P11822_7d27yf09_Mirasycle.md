贪心策略是显然的，每次找到最短的一个区间使得其和 $>$ 上一个区间的和。暴力寻找是 $O(n^2)$ 的。

实际上套一个二分和记忆化复杂度就正确了。以下为证明。

因为记忆化之后，从全局来看长度 $\le \sqrt n$ 的区间只会被遍历到 $1$ 且只有 $O(n\sqrt n)$ 个这样子的区间所以是正确的。对于长度 $> \sqrt n$ 的区间，从某点往前跳的过程中，它们是不重合的，所以单次往前寻找最多遇到 $\dfrac{n}{\sqrt n}=\sqrt n$ 个这样子的区间。所以时间复杂度是 $O(n\sqrt n\log n)$。

这样子会被卡常。因为记忆化用 `std::map`的话常数过大，但是可以发现上述分析中长度 $> \sqrt n$ 的区间是不依赖于记忆化的，所以我们直接用数组保存 $\le \sqrt n$ 的区间记忆化即可。


```cpp
#include<bits/stdc++.h>
#define pb emplace_back
#define fi first
#define se second
#define mp make_pair
using namespace std;
typedef long long ll;
const int maxn=1e5+10;
const int B=210;
void cmax(int &x,int y){ x=x>y?x:y; }
void cmin(int &x,int y){ x=x<y?x:y; }
struct node{ int cnt,lst; ll tot; }S[maxn][B];
int v[maxn],vis[maxn][B],n;
ll pre[maxn],ans[maxn];
ll sum(int l,int r){ return pre[r]-pre[l-1]; }
node solve(int pos,ll s){
	if(!pos||sum(1,pos)<=s) return (node){0,0,0};
	int l=lower_bound(pre+1,pre+pos+1,pre[pos]-s)-pre;
	int L=pos-l+1;
	if(L<=200&&vis[pos][L]) return S[pos][L];
	node z=solve(l-1,sum(l,pos));
	if(L<=200){
		S[pos][L]=(node){z.cnt+1,l-1,z.tot+1ll*l*(z.cnt+1)};
		vis[pos][L]=1;
	}
	return (node){z.cnt+1,pos,z.tot+1ll*l*(z.cnt+1)};
}
int main(){
	ios::sync_with_stdio(false); cin.tie(0); cout.tie(0);
	cin>>n;
	for(int i=1;i<=n;i++) cin>>v[i];
	for(int i=1;i<=n;i++) pre[i]=pre[i-1]+v[i];
	for(int i=1;i<=n;i++){
		node z=solve(i-1,v[i]);
		ans[i]=z.tot; ans[i]+=1ll*(z.cnt+1)*i;
		S[i][0]=(node){z.cnt+1,i-1,ans[i]};
		vis[i][0]=1; ans[i]+=1ll*(z.cnt+2)*(i+1);
	}
	for(int i=1;i<=n;i++) cout<<ans[i]<<" ";
	return 0;
}
```
