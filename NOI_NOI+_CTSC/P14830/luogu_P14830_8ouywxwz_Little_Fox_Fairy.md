有个 border 转回文串的 trick。

对于在长为 $n$ 的字符串 $s$ 上的一个 border，构造字符串 $t=s_1s_ns_2s_{n-1}...$，其在字符串 $t$ 上的表现形式为一段偶数前缀回文串。证明你可以画个图。

套在这题上，考虑 $L=\max(1,k-n),R=\min(n,k-1)$ 的子串 $s[L,R]$，所有 $l+r=k$ 的子串都形如 $s[L+x,R-x]$。

所以把 $s[L,R]$ 这个子串提出来做。

把这个子串按照上面那种方式变换一下，那么问题变为：以奇数位置开头的偶回文串的个数。

直接 Manacher 跑一遍即可。

时间复杂度 $O(nq)$。

```cpp
#include<bits/stdc++.h>
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
using namespace std;
namespace fast_IO {
    // fast_IO...
} using namespace fast_IO;
typedef long long ll;
const int N=5e6+10;

int n,m,a[N];
int f[N];
string s;
inline void Manacher(string s) {
	string t="$@";
	for (auto c : s) t+=c,t+='@';
	int maxxr=0,pos=0;
	int m=t.size();
	rep(i,0,m) f[i]=0;
	rep(i,1,m-1) {
		if (i<maxxr) f[i]=min(f[2*pos-i],maxxr-i);
		while (t[i-f[i]]==t[i+f[i]]) f[i]++;
		if (i+f[i]>maxxr) maxxr=i+f[i],pos=i;
	}
	return ;
}
signed main() {
	cin>>n>>m;
	cin>>s;s=" "+s;
	while (m--) {
		int k;cin>>k;
		int L=max(1,k-n),R=min(n,k-1),len=R-L+1;
		string t;
		rep(i,0,len-1) t+=s[L+i],t+=s[R-i];
		Manacher(t);
		ll res=0;
		rep(i,1,len) {
			if (i&1) res+=(f[i*2+1]+2)/4;
			else res+=f[i*2+1]/4;
		}
		cout<<res<<endl;
	}
	return (0-0);
} 
```
