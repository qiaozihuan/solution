感觉比较好的一个题？

## 题目分析

考虑 dp。枚举右端点 $i$ 与左端点 $j$，如果 $i$ 到 $j$ 可以合并就 $dp_j+1 \to dp_i$。

考虑固定 $i$ 时如何快速枚举 $j$。注意到假设相邻两个合法的 $j$ 分别为 $k'$，$k$，那么必有从 $k'$ 到 $k-1$ 合法且这一段合并的结果与 $k$ 到 $i$ 相等。

于是用一种类似倍增的方法，记录可以从哪里过来。容易发现这样复杂度是对的。最劣的情况大概是全相等的时候，转移次数 $O(n\log n)$。

## AC Code

不要用 `map`，会多一个 $\log$。

不要用 `unordered_map`，会被卡死。

```cpp
// 571247
#include<bits/stdc++.h>
//#include<bits/extc++.h>
//bool Mst;
using namespace std;
namespace wyzfastio
{
//#define usefio
#ifdef usefio
	namespace __getchar{const int bufsize=1<<20;char buf[bufsize<<1],*p1=buf,*p2=buf;inline char getchar(){return (p1==p2&&(p2=(p1=buf)+fread(buf,1,bufsize,stdin),p1==p2))?EOF:(*p1++);}}using __getchar::getchar;
	namespace __putchar{const int bufsize=1<<20;char buf[bufsize<<1],*p=buf;inline void putchar(const char ch){if(p-buf==bufsize) fwrite(buf,1,bufsize,stdout),p=buf;*p++=ch;}inline void flush(){fwrite(buf,1,p-buf,stdout);}}using __putchar::putchar;using __putchar::flush;
	namespace __flusher{struct Flusher{Flusher(){}~Flusher(){flush();}}flusher;}
#endif
	/*---input---*/
	inline void read(unsigned long long &x){char ch=getchar();unsigned long long res=0;while(ch<'0'||ch>'9')ch=getchar();while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res;}
	inline void read(unsigned int &x){char ch=getchar();unsigned int res=0;while(ch<'0'||ch>'9')ch=getchar();while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res;}
	inline void read(long long &x){char ch=getchar();long long f=1;unsigned long long res=0;while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res*f;}
	inline void read(int &x){char ch=getchar();int f=1;unsigned res=0;while(ch<'0'||ch>'9'){if(ch=='-')f=-f;;ch=getchar();}while(ch>='0'&&ch<='9')res=(res<<3)+(res<<1)+ch-'0',ch=getchar();x=res*f;}
	inline void read(char &s){s=getchar();while(s==' '||s=='\n'||s=='\r') s=getchar();}
	inline int read(char *s){int i=0;char ch=getchar();while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();while(!(ch==' '||ch=='\n'||ch=='\r'||ch==EOF)) s[++i]=ch,ch=getchar();s[i+1]='\0';return i;}
	inline void read(std::string &s){char ch=getchar();s.clear();while(ch==' '||ch=='\n'||ch=='\r') ch=getchar();while(!(ch==' '||ch=='\n'||ch=='\r'||ch==EOF)) s.push_back(ch),ch=getchar();}
	template<typename _Tp,typename ...Args>inline void read(_Tp &x,Args &...args){read(x),read(args...);}
	/*---output---*/
	inline void write(const unsigned long long x){if(x<10) putchar(x+'0');else write(x/10),putchar(x%10+'0');}
	inline void write(const long long x){unsigned long long t=x;if(x<0)putchar('-'),t=-x;write(t);}
	inline void write(const unsigned int x){if(x<10) putchar(x+'0');else write(x/10),putchar(x%10+'0');}
	inline void write(const int x){unsigned int t=x;if(x<0)putchar('-'),t=-x;write(t);}
	inline void write(const char x){putchar(x);}
	inline void write(const char *s){while(*s!='\0'&&*s!=EOF)putchar(*s),s++;}
	template<typename _Tp,typename ...Args>inline void write(_Tp x,Args ...args){write(x),write(args...);}
}
using namespace wyzfastio;
using ll=long long;
using ld=long double;
//#define int ll
using pii=pair<int,int>;
const int N=1e6+5;
vector<int> to[N];int a[N],dp[N];
//bool Med;
signed main()
{
//	cerr<<"Memory Size: "<<abs((&Med)-(&Mst))/1024.0/1024<<" MB\n";
//	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
//	freopen("in.in","r",stdin);
//	freopen("out.out","w",stdout);
	int n;
	read(n);
	for(int i=1;i<=n;i++) read(a[i]),a[i]++;
	for(int i=1;i<=n;i++)
	{
		to[i].push_back(i);
		for(int k=a[i]+1;to[i].back();k++)
		{
			int p=to[i].back()-1;
			if((int)to[p].size()<=k-1-a[p]||a[p]>k-1) break;
			to[i].push_back(to[p][k-1-a[p]]);
		}
	}
	for(int i=1;i<=n;i++)
	{
		dp[i]=1e9;
		for(int j:to[i]) dp[i]=min(dp[i],dp[j-1]+1);
	}
	write(dp[n]);
	return 0;
}
```
