### 题目来源

CSP-S 2023 第三题。

### 分析

一个大模拟题目。

开一个结构体，来存：

+ 占用空间大小

+ 对其长度

+ 元素个数

+ 每个元素名称到编号的映射

+ 每个元素的名称、首地址、类型

```cpp
ll sz,k;
int len;
map<string,int> idx;
vector<string> ele;
vector<ll> ad;
vector<int> type;
node() {sz = k = 0,len = 0;}
```
发现元素和子结构体在母结构体中的排列规则与所有定义的元素和结构体在整个空间中的排布规则类似。为了方便，我们把所有定义的元素或者结构体存储在编号为 $0$ 的超级结构体中。

+ 对于一操作，我们按照题目意思，把所有输入的元素或子结构体插入母结构体中，并输出占用空间大小和对齐长度。

+ 对于而操作二，我们把该元素或结构体插入超级结构体中，并输出它在超级结构体中占用的首个空间位置。

+ 对于操作三，根据指引访问空间。

+ 对于操作四，不需要二分，直接线性遍历。如果访问的空间超出了该空间，则输出 ```ERR```。

### 代码

```cpp
#include <bits/stdc++.h>
using namespace std;
namespace IO
{
	constexpr int fsize = 1<<24;
	#define getchar() ((IO::si!=IO::ti||(IO::ti=(IO::si=IO::input)+fread(IO::input,1,IO::fsize,stdin))),IO::si!=IO::ti?*(IO::si++):EOF)
	#define putchar(c) ((IO::out.so!=IO::out.to||(fwrite(IO::out.output,1,IO::fsize,stdout),IO::out.so=IO::out.output)),*(IO::out.so++)=c)
	char input[fsize],*si = input,*ti = input;
	struct output_stream
	{
		char output[fsize],*so = output,*to = output + fsize;
		inline ~output_stream()
		{
			if(so == output) return;
			fwrite(output,1,so-output,stdout);
			so = output;
		}
	}out;
	template<typename T>inline void read(T &x)
	{
		int c = getchar(),p = 1;
		x = 0;
		while(c < 48||c > 57)
		{
			if(c == 45) p = -1;
			c = getchar();
		}
		while(48 <= c&&c <= 57)
		{
			x = (x<<3)+(x<<1)+(c^48);
			c = getchar();
		}
		x *= p;
	}
	template<typename T>inline void write(T x)
	{
		static int c[40],cnt = 0;
		if(x < 0) putchar(45),x = -x;
		if(!x) putchar(48);
		while(x) c[++cnt] = x%10^48,x /= 10;
		while(cnt) putchar(c[cnt--]);
	}
}
using IO::read;
using IO::write;
#define F(i,a,b) for(register int i=a;i<=b;++i)
#define D(i,a,b) for(register int i=a;i>=b;--i)
#define ull unsigned long long
#define ll long long
#define pii pair<int,int>
#define fi first
#define se second
#define N 110
map<string,int> mp;
struct node
{
	ll sz,k;
	int len;
	map<string,int> idx;
	vector<string> ele;
	vector<ll> ad;
	vector<int> type;
	node() {sz = k = 0,len = 0;}
	inline void resize(int _len)
	{
		ele.resize(_len + 3);
		ad.resize(_len + 3);
		type.resize(_len + 3);
	}
	inline void insert(string s,int _type,ll _sz,ll _k)
	{
		idx[s] = ++len;
		ele[len] = s;
		type[len] = _type;
		if(sz % _k) sz = (sz / _k + 1) * _k; 
		ad[len] = sz;
		sz += _sz;
		k = max(k,_k);
	}
	inline void calc()
	{
		if(sz % k) sz = (sz / k + 1) * k; 
	}
}a[110];
int n = 0,m;
int main()
{
	a[0].resize(110);
	mp["byte"] = 1,a[1].sz = a[1].k = 1;
	mp["short"] = 2,a[2].sz = a[2].k = 2;
	mp["int"] = 3,a[3].sz = a[3].k = 4;
	mp["long"] = 4,a[4].sz = a[4].k = 8;
	n = 4;
	read(m);
	while(m--)
	{
		string s,str;
		int op,k,id;
		read(op);
		if(op == 1)
		{
			cin >> s;
			read(k);
			mp[s] = ++n;
			a[n].resize(k);
			while(k--)
			{
				cin >> s >> str;
				id = mp[s];
				a[n].insert(str,id,a[id].sz,a[id].k);
			}
			a[n].calc();
			write(a[n].sz),putchar(32),write(a[n].k);
		}
		else if(op == 2)
		{
			cin >> s >> str;
			id = mp[s];
			a[0].insert(str,id,a[id].sz,a[id].k);
			write(a[0].ad[a[0].len]);
		}
		else if(op == 3)
		{
			cin >> s;
			s = '.' + s + '.';
			ll ret = 0;
			int l = 0,r = s.find('.',1),now = 0;
			while(1)
			{
				str = s.substr(l+1,r-l-1);
				id = a[now].idx[str];
				ret += a[now].ad[id];
				now = a[now].type[id];
				if(r == (int)s.size() - 1) break;
				l = s.find('.',r+1);
				swap(l,r);
			}
			write(ret);
		}
		else
		{
			ll ad;
			read(ad);
			s = "";
			int now = 0;
			while(1)
			{
				if(ad >= a[now].sz) 
				{
					s = "ERR";
					break;
				}
				if(1 <= now&&now <= 4) break;
				F(i,1,a[now].len)
					if(i == a[now].len||a[now].ad[i+1] > ad)
					{
						ad -= a[now].ad[i];
						s += a[now].ele[i];
						now = a[now].type[i];
						if(now > 4) s += '.';
						break;
					}
			}
			F(i,0,(int)s.size()-1) putchar(s[i]);
		}
		putchar(10);
	}
	return 0;
}
```
