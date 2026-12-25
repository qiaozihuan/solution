很牛的题！

先利用 border 的定义，如果存在两个子串 $s[l_1\cdots r_1]=s[l_2\cdots r_2]$，那么对 $\frac{l_1+r_2}2$ 进行 $1$ 的贡献。

然后就是这题最牛牛的一步了，将整个字符串按照 $k$ 中心对称，设这个结果为 $t$，下标为 $[2k-n,2k-1]$。

然后就发现如果有 $[L,R]$，满足 $s[L\cdots R]=t[R\cdots L]$，那么在原串中这两个就是一对 border。

那么我们取出 $s$ 和 $t$ 的下标交集，设为 $[l,r]$ 那么令 $h=[s_lt_ls_{l+1},t_{l+1}\cdots s_rt_r]$，一个偶回文串就是上面满足条件的 $[L,R]$。

于是 manacher 做完了。时间复杂度 $O(qn)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long

const int N=4e6+5;
int n,q,k;
char s[N],s0[N];
int L[N];
char t[N],h[N];

void solve(){
	for(int i=1;i<=n;i++) s0[i]=s[i];
	int len=min(k-1,2*n-k+1);
	if(min(k-1,2*n-k-1)!=k-1) reverse(s0+1,s0+n+1);
	for(int i=1;i<=len;i++) t[2*i-1]=s0[i];
	reverse(s0+1,s0+len+1);
	for(int i=1;i<=len;i++) t[2*i]=s0[i];
	len*=2;
	h[0]='@';
    for(int i=1;i<=len;i++) h[2*i-1]='#',h[2*i]=t[i];
    h[2*len+1]='#';
	int R=0,pos=0;
	for(int i=1;i<=2*len+1;i++) {
		if(i<=R) L[i]=min(L[2*pos-i],R-i+1);
		else L[i]=1;
		while(i+L[i]<=2*len+1&&h[i-L[i]]==h[i+L[i]]) L[i]++;
		if(i+L[i]-1>R) pos=i,R=i+L[i]-1;
	}
	int ans=0;
	for(int i=1;i<=len/2;i++){
		if(i&1) ans+=(L[2*i+1]+2)/4;
		else ans+=L[2*i+1]/4;
	} 
	cout<<ans<<'\n';
}

signed main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>q>>(s+1);
	while(q--){
		cin>>k;
		solve();
	}
	return 0;
}
```
