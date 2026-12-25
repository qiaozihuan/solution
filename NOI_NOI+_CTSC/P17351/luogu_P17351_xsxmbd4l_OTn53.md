令串长为 $n$。

我们可以预处理出 $f_{i,j}$ 表示 $i$ 到 $j$ 这一段是否是满足要求的，即 $[i,j]$ 这一段是不是 $[i+\frac{n}{2},j+\frac{n}{2}]$ 的变换出来的，$g_{i,j}$ 表示 $[j+1,i]$ 是否满足，用 bitset 存储 $f,g$。

那么对于 $4$ 段的形式，答案就是 $f_{i}$ 与 $g_{i+\frac{n}{2}-1}$ 的 $1$ 的个数，对于 $6$ 段的形式，枚举 $i,j$ 需要满足 $f_{j,i+\frac{n}{2}-1}=1$，然后对答案的贡献就是 $f_{i}$ 与 $g_{j-1}$ 的 $1$ 的个数。

复杂度 $O(\frac{n^3}{w})$，只有一个取到了瓶颈，可以通过，喜提最劣解。

```cpp
#include<bits/stdc++.h>
#define double long double
using namespace std;
inline int read(){char c=getchar();int f=1,ans=0;while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();return ans*f;}
const int N=20010;
bitset<15000>f[N],g[N];
int h[N];
int n,ans;
string s,t; 
unordered_map<string,int>mp; 
main(){
	n=read();cin>>s;s=s+s;
	t=s;
	for (auto &i:t){
		if (i=='l') i='r';
		else if (i=='r') i='l';
		else if (i=='u') i='d';
		else if (i=='d') i='u';
	}
	for (int i=n+n/2-1;i>=0;i--) for (int j=i;j<min(2*n,i+n/2);j++) if (s[i]==t[j+n/2]&&s[j]==t[i+n/2]&&(j-i+1<=2||f[i+1][j-1])){
		f[i].set(j);
		if (i-1>=0) g[j].set(i-1);
	}
	for (int i=0;i<n;i++) ans+=(f[i]&g[i+n/2-1]).count();
	for (int i=0;i<n;i++){
		string tmp=s.substr(i,n);
		if (mp.count(tmp)) continue;mp[tmp]=1; 
		for (int j=i+1;j<i+n/2;j++) if (f[j][i+n/2-1]) ans+=(f[i]&g[j-1]).count();
	}
	cout <<ans<<endl;
    return 0;
}
```
