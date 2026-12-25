因为求的是 $s$ 对应 $(AB)^iC$ 的个数，所以可以把 $(AB)^i$ 和 $C$ 分别看作一个整体。

考虑枚举 $AB$，显然，$AB$ 作为字符串 $s$ 的前缀，所以直接枚举每个前缀。而后再枚举 $C$，显然 $C$ 是 $s$ 的后缀。注意 $AB,C$ 不能有交，枚举次数为 $n^2$ 级别。

因为如果 $AB,i$ 分别被固定，则 $C$ 也被固定，所以变为枚举 $AB,i$。枚举 $i$ 是调和级数级别，所以枚举次数为 $n\ln n$ 级别。

检查合法性的过程需要用到字符串哈希处理，有些卡常，具体见代码。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int unsigned long long
#define fr first
#define sc second
inline int read(){
    int res=0,f=1;char c=getchar();
    while (c<'0'||c>'9') {if (c=='-') f=-1;c=getchar();}
    while (c>='0'&&c<='9') {res=res*10+(c-'0');c=getchar();}
    return res*f;
}
inline string readstr(){
	string rs="";
	char ch=getchar();
	while (ch<'a'||ch>'z') ch=getchar();
	while (ch>='a'&&ch<='z') rs+=ch,ch=getchar();
	return rs;
}
const int N=(1ll<<20)+5,B=131;
int n,p[N],hsh[N],pre[N],sum[N][27],suf[N],c[27];
void solve(string s){
	n=s.size(),s=' '+s;
	for (int i=1;i<=n;i++){
		hsh[i]=(hsh[i-1]+p[i]*(s[i]-'a'+1));
		if ((++c[s[i]-'a'])&1) pre[i]=pre[i-1]+1;
		else pre[i]=pre[i-1]-1;
		sum[i][pre[i]]++;
	}
	for (int i=1;i<=n;i++){
		for (int j=1;j<=26;j++)
			sum[i][j]+=sum[i][j-1];
		for (int j=0;j<=26;j++)
			sum[i][j]+=sum[i-1][j];
	}
	for (int i=0;i<26;i++)
		c[i]=0;
	for (int i=n;i>=1;i--){
		if ((++c[s[i]-'a'])&1) suf[i]=suf[i+1]+1;
		else suf[i]=suf[i+1]-1;
	}
	int rs=0;
	for (int i=2;i<=n;i++)//枚举 AB
		for (int j=i+1;j<=n;j+=i){//枚举 C
			rs+=sum[i-1][suf[j]];
			if (hsh[i]*p[j-1]!=hsh[j+i-1]-hsh[j-1])
				break;
		}
	for (int i=0;i<26;i++)
		c[i]=0;
	for (int i=1;i<=n;i++){
		pre[i]=suf[i]=0;
		for (int j=0;j<=26;j++)
			sum[i][j]=0;
	}
	cout<<rs<<'\n';
}
signed main(){
	int T=read();
	p[0]=1;
	for (int i=1;i<N;i++)
		p[i]=p[i-1]*B;
	while (T--){
		string s=readstr();
		solve(s);
	}
	return 0;
}
```
