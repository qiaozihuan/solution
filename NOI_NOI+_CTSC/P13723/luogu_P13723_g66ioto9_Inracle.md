首先匹配名称是可以用 AC 自动机简单做的，现在我们的问题是如何快速维护当前是否合法。把每个大学抽象成点，对手关系抽象成边，那么**每条边所连接的两个点对应大学的出现次数必须相等**。

考虑**和哈希**：对于每条边**随机赋权**为 $w$，给这条边所连接的两个点的点权 $a_u,a_v$ 分别加上 $w,-w$。设每个大学出现次数为 $f_i$，如果最后 $\sum_{i=1}^{n}f_iw_i=0$，我们就认为当前是一个合法的报道。这样正确性是有的。

那么在大学的名称插入 AC 自动机的同时，把这个点权 $a_i$ 也丢进里面就是了。

注意要用 `getline` 之类的东西。时间复杂度是线性。

```cpp
#include<bits/stdc++.h>
#define i128 __int128
#define ll long long
#define ull unsigned long long
#define db double
#define ldb long double
#define Pii pair<int,int>
#define fi first
#define se second
#define inline
#define f(x,y) fixed<<setprecision(y)<<x
#define gc() (p1==p2&&(p2=(p1=buf)+fread(buf,1,rp,stdin),p1==p2)?EOF:*p1++)

using namespace std;
const int N=1e5+10;
const int M=1e6+10;
const int rp=1e6+10;

int n,m,k,cnt,b[N]; ll ans,p[M]; string s;
int son[M][28],to[M];
mt19937 mt(time(0));
queue<int> q;
char buf[rp],*p1=buf,*p2=buf;

inline int read()
{
	int x=0,f=1; char c=0;
	while(!isdigit(c)) {if(c=='-') f=-1; c=gc();}
	while(isdigit(c)) x=(x<<3)+(x<<1)+(c^48),c=gc();
	return x*f;
}

inline char read_ch()
{
	char c=0;
	while((!isalpha(c))&&(!isdigit(c))) c=gc();
	return c;
}

inline void update(int id,int x,int w)
{
	if(w>=s.size()) {b[x]=id; return;}
	if(!son[id][s[w]-'a']) son[id][s[w]-'a']=++cnt;
	update(son[id][s[w]-'a'],x,w+1);
}

inline void rdstr(string &s)//读入整行字符串
{
	getline(cin,s);
	for(auto &a:s) if(a==' ') a='z'+1;
}

signed main()
{
	cin.tie(0)->sync_with_stdio(0);
	cin>>n>>m>>k; rdstr(s); int u,v,w;//干掉换行
	for(int i=1;i<=n;++i) rdstr(s),update(0,i,0);//插入字符串
	for(int i=1;i<=m;++i) cin>>u>>v,w=mt(),p[b[u]]+=w,p[b[v]]-=w;//求点权
	for(int i=0;i<=26;++i) if(son[0][i]) q.push(son[0][i]);
	while(!q.empty())//求 fail
	{
		int x=q.front(); q.pop();
		for(int i=0;i<=26;++i)
			if(!son[x][i]) son[x][i]=son[to[x]][i];
			else
			{
				to[son[x][i]]=son[to[x]][i];
				p[son[x][i]]+=p[son[to[x]][i]];
				q.push(son[x][i]);
			}
	}
	rdstr(s);//干掉换行
	while(k--)
	{
		rdstr(s); ans=0;//清零
		for(int i=0,j=0;i<s.size();++i)//开始匹配
		{
			j=son[j][s[i]-'a'];
			ans+=p[j];
		}
		cout<<(ans?"no":"yes")<<"\n";
	}
	return 0;
}
```
