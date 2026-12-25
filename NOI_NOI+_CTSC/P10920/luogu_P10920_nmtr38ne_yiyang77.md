模拟赛时只会 $O(n^3)$ , 创过了60分。赛后结合了zwyx大佬的代码和DS的优化。

---
该题对我来说没有不是 $O(n^2)$ 左右的算法，所以考虑使用 `bitset` 优化.

将每 $64$ 个分为一组,用一个 ull 记录。显然 $?$ 对判断没有影响，两段无法相等当且仅当某一位一个为 $0$ ，一个为 $1$ 。用 $f$ 记录为 $0$ 的点，$g$ 记录为 $1$ 的点,符合标准的为 $g$ 和 $f$ 与起来为 $0$ 的位置。枚举答案 len 和每 $64$ 位的起点，则可以计算出
$w$ 为相邻 $64$ 位的情况，查询长度为 len 的答案是否存在即是将所有 $w$ 拼在一起后是否有长度大于等于 len 的 $0$ 串。注意，最后一段可能不足 $64$ 位需要将其余高位补为 $1$ ,不然会算重。

但是对于 $len$ 小于 $64$ 的上面计算会出问题，所以对于这种情况，我们直接暴力查找。

总复杂度： $O(n*64+\frac{n^2}{64})$ 
```
#include<bits/stdc++.h>
using namespace std;
typedef unsigned long long ull;
const int B=1<<6,N=1e5+7,M=1575;
int t,n;
string s;
ull f[M],g[M];
inline ull getf(int l){
	int len=l&63;
	if(!len)return f[l>>6];
	int r=l+64;
	ull x=f[l>>6]>>len,y=f[r>>6]&((1ull<<(r&63))-1);
	return x|(y<<(64-len));
}
inline ull getg(int l){
	int len=l&63;
	if(!len)return g[l>>6];
	int r=l+64;
	ull x=g[l>>6]>>len,y=g[r>>6]&((1ull<<(r&63))-1);
	return x|(y<<(64-len));
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(nullptr);cout.tie(nullptr);
	cin>>t;
	while(t--){
		cin>>n>>s;
		int k=n/B+1,ans=0;
		for(int i=0;i<=k;i++)f[i]=g[i]=0;
		for(int i=0;i<n;i++){
			if(s[i]=='0')f[i>>6]|=1ull<<(i&63);
			if(s[i]=='1')g[i>>6]|=1ull<<(i&63);
		}
		ull a,b,c,d,w;int cnt=0,maxn=0;
		for(int len=n/2;len>=64;len--){
			cnt=0,maxn=0;int i=0;
			for(;(i+1)*64-1+len<n;i++){
				a=getf(i*64),b=getg(i*64+len),c=getg(i*64),d=getf(i*64+len);
				w=(a&b)|(c&d);
				if(!w)cnt+=64;
				else{
					cnt+=__builtin_ctzll(w);
					maxn=max(maxn,cnt);
					cnt=__builtin_clzll(w);
				}
			}
			a=getf(i*64),b=getg(i*64+len),c=getg(i*64),d=getf(i*64+len);
			w=((1ull<<64)-1)^((1ull<<n-64*i-len)-1)|(a&b)|(c&d);
			if(!w) cnt+=64,maxn=max(maxn,cnt);
			else{
				cnt+=__builtin_ctzll(w),maxn=max(maxn,cnt);
				cnt=__builtin_clzll(w),maxn=max(maxn,cnt);
			}
			if(maxn>=len){
				ans=len;break;
			}
		}
		if(ans){
			cout<<ans<<'\n';continue;
		}
		bool ok;
		for(int len=min(n/2,63),cnt,maxn;len>=1;len--){
			cnt=0,maxn=0;ok=0;
			for(int i=0;i+len<n;i++){
				if(s[i]!='?'&&s[i+len]!='?'&&s[i]!=s[i+len]){
					maxn=max(maxn,cnt),cnt=0;
				}
				else{
					++cnt;
					if(cnt>=len){ok=1;break;}
				}
			}maxn=max(maxn,cnt);
			if(ok||maxn>=len){ans=len;break;}
		}cout<<ans<<'\n';
	}
	return 0;
}
```
