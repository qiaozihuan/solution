## solution

如果存在相同颜色的边，无非两种前进方式：

1. 改变自己
2. 改变其他所有

乍一看，好像对两种前进的方式取个 $\min$ 就好了，但是问题是，你到 $v$ 时你不知道来时的路颜色是否更改，因为如果更改就会对下一次的第二种前进方式产生影响。

我们进行一次大分讨 (你只需要讨论连续两次的行进方式即可，容易发现其他情况没有影响)，发现其实就只多了一种情况，也就是上一次选第 $1$ 种办法，而下一次却选了第 $2$ 种办法，那我们就考虑把它用路径刻画出来。

但是似乎现有的点可以刻画的信息不够，那就加点！

对于每一个原图上的点我们都添加 $k$ 个虚点，$k$ 就是直接相连的边的不同颜色数。

此时你要考虑如何使用虚点，消除掉前一个点的影响，首先对于第一种情况我们还是正常连边即 $u\to v$。

然后我们用虚点刻画第二种方案，即 $u\to k\
 cost \ 0$ 加上 $k\to v\ cost\ tot-p_i$。

第三种情况也就十分显然了，直接连 $v\to k\ cost\ 0$ 即可。

也就是说如果你在前往 $v$ 的时候选择了第二种而到达 $u$ 时选择了第一种，那么此时到达 $u$ 的边的花费就可以不要了，由上方连边我们就可以找到一条路径，使得由 $u$ 的前驱到达 $v$ 只花费 $tot_u-p_{u,v}$。

## code

```cpp
#include<bits/stdc++.h>
namespace fast_IO {
#define IOSIZE 1000000
	char ibuf[IOSIZE], obuf[IOSIZE], *p1 = ibuf, *p2 = ibuf, *p3 = obuf;
#define getchar() ((p1==p2)and(p2=(p1=ibuf)+fread(ibuf,1,IOSIZE,stdin),p1==p2)?(EOF):(*p1++))
#define putchar(x) ((p3==obuf+IOSIZE)&&(fwrite(obuf,p3-obuf,1,stdout),p3=obuf),*p3++=x)
#define isdigit(ch) (ch>47&&ch<58)
#define isspace(ch) (ch<33)
	template<typename T> inline T read() { T s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s * w; }
	template<typename T> inline bool read(T &s) { s = 0; int w = 1; char ch; while (ch = getchar(), !isdigit(ch) and (ch != EOF)) if (ch == '-') w = -1; if (ch == EOF) return false; while (isdigit(ch)) s = s * 10 + ch - 48, ch = getchar(); return s *= w, true; }
	template<typename T> inline void print(T x) { if (x < 0) putchar('-'), x = -x; if (x > 9) print(x / 10); putchar(x % 10 + 48); }
	inline bool read(char &s) { while (s = getchar(), isspace(s)); return true; }
	inline bool read(char *s) { char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) *s++ = ch, ch = getchar(); *s = '\000'; return true; }
	inline void print(char x) { putchar(x); }
	inline void print(char *x) { while (*x) putchar(*x++); }
	inline void print(const char *x) { for (int i = 0; x[i]; i++) putchar(x[i]); }
	inline bool read(std::string& s) { s = ""; char ch; while (ch = getchar(), isspace(ch)); if (ch == EOF) return false; while (!isspace(ch)) s += ch, ch = getchar(); return true; }
	inline void print(std::string x) { for (int i = 0, n = x.size(); i < n; i++) putchar(x[i]); }
	inline bool read(bool &b) { char ch; while(ch=getchar(), isspace(ch)); b=ch^48; return true; }
	inline void print(bool b) { putchar(b+48); }
	template<typename T, typename... T1> inline int read(T& a, T1&... other) { return read(a) + read(other...); }
	template<typename T, typename... T1> inline void print(T a, T1... other) { print(a), print(other...); }
	struct Fast_IO { ~Fast_IO() { fwrite(obuf, p3 - obuf, 1, stdout); } } io;
	template<typename T> Fast_IO& operator >> (Fast_IO &io, T &b) { return read(b), io; }
	template<typename T> Fast_IO& operator << (Fast_IO &io, T b) { return print(b), io; }
#define cout io
#define cin io
#define endl '\n'
} using namespace fast_IO;
using namespace std;
#define int long long

const int N=2e6+15;
const int inf=1e18;

int h[N],to[N],ne[N],w[N],idx=0;
int dis[N];
bool vis[N];
struct line 
{
    int v,col,cost;
};
vector<line> li[N];
int n,m,cnt;
map<int,int> col,tot,point;

void add(int u,int v,int val)
{
    // cout<<u<<" "<<v<<" "<<val<<endl;
    to[++idx]=v;
    ne[idx]=h[u];
    h[u]=idx;
    w[idx]=val;
}

void get_dis()
{
    priority_queue<pair<int,int>,vector<pair<int,int>>,greater<pair<int,int>>> q;
    for(int i=1;i<=cnt;i++)
        dis[i]=inf;
    dis[1]=0;
    q.push({dis[1],1});
    while(!q.empty())
    {
        int u=q.top().second;
        q.pop();
        if(vis[u]) continue;
        vis[u]=1;
        for(int i=h[u];i!=-1;i=ne[i])
        {
            int v=to[i];
            if(dis[v]>dis[u]+w[i])
                dis[v]=dis[u]+w[i],q.push({dis[v],v});
        }
    }
}

signed main()
{
    memset(h,-1,sizeof h);
	cin>>n>>m;
    cnt=n;
    for(int i=1;i<=m;i++)
    {
        int u,v,col,cost;
        cin>>u>>v>>col>>cost;
        li[u].push_back({v,col,cost});
        li[v].push_back({u,col,cost});
    }
    for(int i=1;i<=n;i++)
    {   
        for(auto p:li[i])
        {
            tot[p.col]+=p.cost;
            col[p.col]++;
        }
        for(auto p:li[i])
        {
            if(col[p.col]==1) add(i,p.v,0);
            else
            {
                add(i,p.v,p.cost);
                if(!point[p.col]) point[p.col]=++cnt;
                int fp=point[p.col];
                add(i,fp,0);
                add(p.v,fp,0);
                add(fp,p.v,tot[p.col]-p.cost);
            } 
        }
        tot.clear();
        col.clear();
        point.clear();
    }
    get_dis();
    if(dis[n]==inf) cout<<-1<<endl;
    else cout<<dis[n]<<endl;
    return 0;
}
```
