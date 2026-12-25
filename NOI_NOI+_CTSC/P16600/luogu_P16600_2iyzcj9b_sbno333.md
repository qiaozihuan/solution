细节很多啊，假做法咋过的？我这里写一下我赛时的假做法。

考虑 $|T|$ 很小，我们考虑每个位置最终是不变或者 $T$ 的某个位置的字符。

直接刻画，设 $f_i$ 表示 $i$ 位置最终是 $T$ 的哪个下标的字符，然后发现 $f_{i+1}$ 不能比 $f_i+1$ 还大，否则操作 $f_{i+1}$ 的必然在 $f_i$ 之后操作的，但是这样 $f_i$ 就是 $f_{i+1}-1$，矛盾！所以就是这个，还有一些细节，我们设 $f_i=0$ 表示这个位置没被覆盖。

然后最后必须是 $f_n=0$ 或者 $f_n=|T|$，我们可以添加 $f_{n+1}=0$ 来限制，$f_0=0$ 限制同理。

另外，如果 $f_i=0$，$f_{i-1}$ 要么是 $0$，要么是 $|T|$，否则就是凭空消失。

容易发现这样就够了（假的，其实断崖下降必须下降成 $1$），我们可以对着 $f$ 数组构造操作。

然后考虑两边一块匹配。

设 $dp_{i,j,k}$ 表示考虑了前 $i$ 个和后 $i$ 个位置 $f_i=j$，$f_{n-i+1}=k$，是否成立。

可以用 `bitset` 优化。

最后在 $\frac{n}{2}$ 看一下衔接处即可。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
//const int mod=1000000007;
unsigned long long u=((~0ull)^1);
string s,t;
unsigned long long p[129];
unsigned long long did(unsigned long long x){
	bool fl;
	fl=(x&1);
	x&=u;
	if(!x)return fl;
	x=(x&((~x)+1));
	x=(u^(x-1));
	return (x|fl);
}
unsigned long long dp[69],g[69];
void _main(){
	cin>>s>>t;
	int n,m;
	n=s.size(),m=t.size();
	s='.'+s;
	t='.'+t;
	for(int i=0;i<129;i++){
		p[i]=0;
	}
	
	for(int i=1;i<=m;i++){
		p[t[i]]^=(1ull<<i);
	}
	for(int i=0;i<=m+2;i++){
		dp[i]=g[i]=0;
	}
	dp[0]=1;
	unsigned long long h;
	h=(1ull<<(m+1))-1;
	for(int i=1;i+i<=n+1;i++){
		for(int j=0;j<=m;j++){
			g[j+1]|=((did(dp[j])>>1)&h);
			if(dp[j]&1)g[j+1]|=(1ull<<m),g[j+1]|=1;
		}
		g[0]=(g[m+1]|g[1]);
		for(int j=m;j>=1;j--){
			g[j]|=g[j+1];
		}
		for(int j=1;j<=m;j++){
			bool fl;
			fl=((g[j]&1)&&(t[j]==s[n-i+1]));
			g[j]&=p[t[j]];
			g[j]|=fl;
		}
		bool fl;
		fl=((g[0]&1)&&(s[i]==s[n-i+1]));
		g[0]&=p[s[i]];
		g[0]|=fl;
		for(int i=0;i<=m;i++){
			dp[i]=g[i];
			g[i]=0;
		}
	}
	if(n&1){
		for(int i=0;i<=m;i++){
			if(dp[i]&(1ull<<i)){
				cout<<"Yes"<<endl;
				return;
			}
		}
		cout<<"No"<<endl;
		return;
	}
	if(dp[0]&1){
		cout<<"Yes"<<endl;
		return;
	}
	if(dp[m]&1){
		cout<<"Yes"<<endl;
		return;
	}
	if(dp[0]&2){
		cout<<"Yes"<<endl;
		return;
	}
	for(int i=1;i<=m;i++){
		if(dp[i]&((1ull<<(i+2))-1)){
			cout<<"Yes"<<endl;
			return;
		}
	}
	cout<<"No"<<endl;
	return;
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	int t;
	cin>>t;
	while(t--){
		_main();
	}
	return 0;
}
```
