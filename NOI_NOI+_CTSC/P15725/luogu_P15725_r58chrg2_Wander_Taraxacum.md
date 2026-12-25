### [传送门](https://www.luogu.com.cn/problem/P15725)

打模拟赛遇见了这一题。纪念我第一题真正靠自己写出来的紫题。

感觉几档部分分非常有引导价值。

::::info[最朴素的暴力]{open}
最朴素的想法就是暴力拼串然后一个一个比较，在比较的时候可以使用二分来小小的优化一下。

洛谷实际通过了八个点，可喜可贺。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,x,y) for(int i=x;i<=y;++i)
#define dep(i,x,y) for(int i=x;i>=y;--i)
#define int long long
#define N 200005
#define endl '\n'
#define MAX 1145141919810
using namespace std;
inline int read(){
	int ret=0,sgn=0,ch=getchar();
	while(!isdigit(ch))sgn|=ch=='-',ch=getchar();
	while(isdigit(ch))ret=ret*10+ch-'0',ch=getchar();
	return sgn?-ret:ret;
}
inline void wr(int x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)wr(x/10);
    putchar(x%10+48);
}
inline void write(int x){
	wr(x);putchar('\n');
}
int n,m,q,a[N],k;
string s[N],t[N];
inline int lcp(string a,string b){
    int l=0,r=min(a.size(),b.size()),ans=0;
    while(l<=r){
        int mid=(l+r)/2;
        if(a.compare(0,mid,b,0,mid)==0)ans=mid,l=mid+1;
        else r=mid-1;
    }
    return ans;
}
signed main(){
	freopen("lcp.in","r",stdin);
	freopen("lcp.out","w",stdout);
	//ios::sync_with_stdio(0);
	//cin.tie(0);cout.tie(0);
	//mt19937 Rand(time(0));
	n=read();rep(i,1,n)getline(cin,s[i]);
	m=read();rep(i,1,m)getline(cin,t[i]);
	q=read();
	while(q--){
		k=read();string tmp="";int ans=0;
		rep(i,1,k)tmp+=t[read()];
		rep(i,1,n)ans+=lcp(tmp,s[i]);
		write(ans);
	}
	return 0;
}


```
::::

::::info[SubTask1]{open}
在最朴素的暴力里面，我们会发现问题难在查找公共前缀，所以考虑使用数据结构来维护，不难想到用 Trie。

我们将所有的 $s_i$ 插入 Trie，对于 Trie 上每一个节点 $u$，我们维护两个信息。
- $cnt_u$ 表示有多少个字符串经过 $u$。
- $sum_u$ 表示从根到节点 $u$ 的路径上所有 $cnt$ 的和。

对于每一次询问，我们根据输入的 $a_i$ 的顺序枚举每个 $t_{a_i}$ 中的字符，在 Trie 上面上下移动。

如果当前字符所对应的边不存在，说明之后的字符都不可能继续贡献答案，可以立即结束。

如果到达节点 $u$，那么答案就是 $sum_u$。

如果一个字符都没有匹配，答案就是 $0$。

由于所有询问实际拼接出的字符串总长度不超过 $2\times 10^5$，可以直接枚举所有字符。

即使中途失配，变量 $u$ 仍然停留在最后一个成功匹配的结点，所以直接输出 $sum_u$ 即可。

时间复杂度 $O(\sum \left | s_i \right | + \sum \left | u \right |) $，空间复杂度 $O(\sum \left | s_i \right | + \sum \left | t_i \right |) $。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,x,y) for(int i=x;i<=y;++i)
#define dep(i,x,y) for(int i=x;i>=y;--i)
#define int long long
#define N -114514
#define endl '\n'
#define MAX 1145141919810
using namespace std;
const int SIZE=1<<14;
inline char getc(){
	static char buf[SIZE],*begin=buf,*end=buf;
	if(begin==end){
		begin=buf;
		end=buf+fread(buf,1,SIZE,stdin);
	}
	return *begin++;
}
inline int read(){
	int ret=0,sgn=0,ch=getc();
	while(!isdigit(ch))sgn|=ch=='-',ch=getc();
	while(isdigit(ch))ret=ret*10+ch-'0',ch=getc();
	return sgn?-ret:ret;
}
inline void wr(int x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)wr(x/10);
    putchar(x%10+48);
}
inline void write(int x){
	wr(x);putchar('\n');
}

const int M=200005;
int n,m,q,tot,ch[M][26],cnt[M];
int sum[M];
vector<string>t;

inline void ins(const string&s){
	int u=0;
	for(char c:s){
		int x=c-'a';
		if(!ch[u][x])ch[u][x]=++tot;
		u=ch[u][x];cnt[u]++;
	}
}

inline void dfs(int u,int s){
	if(u)sum[u]=s+cnt[u];
	rep(c,0,25)if(ch[u][c])dfs(ch[u][c],u?sum[u]:0);
}

signed main(){
	//freopen(".in","r",stdin);
	//freopen(".out","w",stdout);
	cin>>n;
	string s;
	rep(i,1,n)cin>>s,ins(s);
	dfs(0,0);
	cin>>m;t.resize(m+1);
	rep(i,1,m)cin>>t[i];
	cin>>q;
	while(q--){
		int k,u=0;bool ok=1;cin>>k;
		rep(i,1,k){
			int x;cin>>x;
			if(!ok)continue;
			for(char c:t[x]){
				int v=ch[u][c-'a'];
				if(!v){ok=0;break;}
				u=v;
			}
		}
		write(ok?sum[u]:0);
	}
	return 0;
}
```
::::

::::info[SubTask2]{open}
每次询问的字符串就是某个完整的 $t_j$。

因此，可以提前计算每个 $t_j$ 的答案。

1. 从 Trie 根结点开始枚举 $t_j$ 的字符。
2. 如果对应的边不存在就停止。
3. 当前最后到达的节点是 $u$，答案即为 $sum_u$。

之后每次查询直接输出预处理的答案即可。

时间复杂度 $O(\sum \left | s_i \right | + \sum \left | t_i \right |+q) $，空间复杂度 $O(\sum \left | s_i \right | + m) $。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,x,y) for(int i=x;i<=y;++i)
#define dep(i,x,y) for(int i=x;i>=y;--i)
#define int long long
#define N -114514
#define endl '\n'
#define MAX 1145141919810
using namespace std;
const int SIZE=1<<14;
inline char getc(){
	static char buf[SIZE],*begin=buf,*end=buf;
	if(begin==end){
		begin=buf;
		end=buf+fread(buf,1,SIZE,stdin);
	}
	return *begin++;
}
inline int read(){
	int ret=0,sgn=0,ch=getc();
	while(!isdigit(ch))sgn|=ch=='-',ch=getc();
	while(isdigit(ch))ret=ret*10+ch-'0',ch=getc();
	return sgn?-ret:ret;
}
inline void wr(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)wr(x/10);
	putchar(x%10+48);
}
inline void write(int x){
	wr(x);putchar('\n');
}

const int M=200005;
int n,m,q,tot,ch[M][26],cnt[M];
int sum[M],ans[M];

inline void ins(const string&s){
	int u=0;
	for(char c:s){
		int x=c-'a';
		if(!ch[u][x])ch[u][x]=++tot;
		u=ch[u][x];cnt[u]++;
	}
}

inline void dfs(int u,int s){
	if(u)sum[u]=s+cnt[u];
	for(int c=0;c<26;c++)if(ch[u][c])dfs(ch[u][c],u?sum[u]:0);
}

inline int qry(const string&s){
	int u=0;
	for(char c:s){
		int v=ch[u][c-'a'];
		if(!v)break;
		u=v;
	}
	return sum[u];
}

signed main(){
//	freopen("lcp.in","r",stdin);
//	freopen("lcp.out","w",stdout);
	//ios::sync_with_stdio(0);
	//cin.tie(0);cout.tie(0);
	//mt19937 Rand(time(0));
	n=read();
	string s;
	rep(i,1,n)cin>>s,ins(s);
	dfs(0,0);
	m=read();
	rep(i,1,m)cin>>s,ans[i]=qry(s);
	q=read();
	while(q--){
		int k,x;k=read();x=read();
		write(ans[x]);
	}
	return 0;
}
```
::::

::::info[SubTask3]{open}
这个子任务中 Trie 的结点数量不超过 $2000$。

由于同一个较长的 $t_i$ 可以在多次询问中出现，而我们仍然不能每次真正构造完整的拼接字符串，但是可以使用字符串哈希求出拼接字符串任意前缀的哈希值。

对于 $t_i$ 预处理其所有前缀的双哈希。对于每一次查询，预处理两个东西。

- $len_i$ 表示前 $i$ 个字符串的总长度。
- $h_i$ 表示前 $i$ 个字符拼接之后的哈希。

要求拼接前 $x$ 个字符的哈希时，我们用二分找到 $x$ 落在哪一个 $t_{a_p}$ 中，使用前 $p-1$ 个完整字符的哈希，再拼接 $t_{a_p}$ 的一个前缀。

对于 Trie 中的每个结点，保存根到该结点所表示字符串的哈希，以及该结点的 $sum$。

判断拼接字符串长度为$x$ 的前缀是否存在于 Trie 中，只需查询对应哈希是否出现。

“长度为 $x$ 的前缀存在”具有单调性，因此可以二分最大可匹配长度。

本子任务中 Trie 很小，可以使用 ```map<pair<int,int>,long long>``` 保存哈希。

时间复杂度 $O(\sum \left | s_i \right | + \sum \left | t_i \right |+ \sum k \log D \log k) $，其中 $D$ 是最长的 $s_i$ 的长度。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,x,y) for(int i=x;i<=y;++i)
#define dep(i,x,y) for(int i=x;i>=y;--i)
#define int long long
#define N -114514
#define endl '\n'
#define MAX 1145141919810
using namespace std;
const int SIZE=1<<14;
inline char getc(){
	static char buf[SIZE],*begin=buf,*end=buf;
	if(begin==end){
		begin=buf;
		end=buf+fread(buf,1,SIZE,stdin);
	}
	return *begin++;
}
inline int read(){
	int ret=0,sgn=0,ch=getc();
	while(!isdigit(ch))sgn|=ch=='-',ch=getc();
	while(isdigit(ch))ret=ret*10+ch-'0',ch=getc();
	return sgn?-ret:ret;
}
inline void wr(int x){
	if(x<0)putchar('-'),x=-x;
	if(x>9)wr(x/10);
	putchar(x%10+48);
}
inline void write(int x){
	wr(x);putchar('\n');
}

const int M=200005;
const int P1=1000000007,P2=1000000009,B1=313,B2=317;

int n,m,q,tot,mx,ch[2005][26],cnt[2005],sz[M];
int sm[2005],pw1[M],pw2[M];
vector<int>h1[M],h2[M];
map<pair<int,int>,int>mp;

void ins(const string&s){
	int u=0;
	for(char c:s){
		int x=c-'a';
		if(!ch[u][x])ch[u][x]=++tot;
		u=ch[u][x];cnt[u]++;
	}
}

void dfs(int u,int a,int b,int s){
	if(u)sm[u]=s+cnt[u],mp[{a,b}]=sm[u];
	for(int c=0;c<26;c++)if(ch[u][c]){
		int v=ch[u][c];
		int x=(a*B1+c+1)%P1,y=(b*B2+c+1)%P2;
		dfs(v,x,y,u?sm[u]:0);
	}
}

signed main(){
	pw1[0]=pw2[0]=1;
	rep(i,1,M-1)pw1[i]=pw1[i-1]*B1%P1,pw2[i]=pw2[i-1]*B2%P2;
	n=read();
	string s;
	rep(i,1,n)cin>>s,ins(s),mx=max(mx,(int)s.size());
	dfs(0,0,0,0);
	m=read();
	rep(i,1,m){
		cin>>s;sz[i]=s.size();
		h1[i].assign(sz[i]+1,0);h2[i].assign(sz[i]+1,0);
		rep(j,0,sz[i]-1){
			int c=s[j]-'a'+1;
			h1[i][j+1]=(h1[i][j]*B1+c)%P1;
			h2[i][j+1]=(h2[i][j]*B2+c)%P2;
		}
	}
	q=read();
	while(q--){
		int k;k=read();
		vector<int>a(k+1),l(k+1);
		vector<int>x(k+1),y(k+1);
		rep(i,1,k){
			a[i]=read();int v=a[i];
			l[i]=l[i-1]+sz[v];
			x[i]=(x[i-1]*pw1[sz[v]]+h1[v].back())%P1;
			y[i]=(y[i-1]*pw2[sz[v]]+h2[v].back())%P2;
		}
		int lo=1,hi=min(mx,l[k]),ans=0;
		while(lo<=hi){
			int md=(lo+hi)>>1;
			int p=lower_bound(l.begin()+1,l.end(),md)-l.begin();
			int r=md-l[p-1],v=a[p];
			int a1=(x[p-1]*pw1[r]+h1[v][r])%P1;
			int a2=(y[p-1]*pw2[r]+h2[v][r])%P2;
			auto it=mp.find({a1,a2});
			if(it!=mp.end())ans=it->second,lo=md+1;
			else hi=md-1;
		}
		write(ans);
	}
	return 0;
}
```
::::

::::info[SubTask4]{open}
满分做法与子任务3的主要思想相同，但需要严格控制常数和空间。

## Trie 上答案的意义
我们将所有的 $s_i$ 插入 Trie。

对于非根节点 $u$，令 $cnt_u$ 为经过 $u$ 的字符串个数。

假设字符串 $x$ 在 Trie 上匹配到了节点 $v$，则每个 $s_i$ 对答案的贡，可以按照公共前缀的每个字符分别统计。

第 $j$ 个字符能够贡献 $1$，当且仅当 $s_i$ 经过节点 $v_j$。因此第 $j$ 层总共贡献 $cnt_{v_j}$。

所以 $\sum LCP(x,s_i)=\sum_{i=1}^{d} cnt_{v_i}$，其中 $v$ 表示匹配到节点的路径。

我们在 DFS 中计算 $sum_u=sum_{fa(u)}+cnt_u$，如果查询字符串能够匹配到的最深节点 $u$，答案就是 $cnt_{v_j}$。

## 保存所有 Trie 前缀
每个 Trie 结点唯一对应一个非空字符串，即根到该结点路径上的字符。

DFS 时计算这个字符串的双哈希，并保存 ```{{哈希值},sum_u}```。

将所有记录排序，之后可以通过二分判断一个字符串是否为某个 $s_i$ 的前缀。

Trie 结点总数不超过 $\sum \left | s_i \right | \le 2 \times 10^5$。

## 计算拼接字符串的前缀哈希
对于每一个 $t_i$ 我们预处理器前缀哈希。

对于每一次询问，我们设 $L_i=\sum_{j-1}^{i} \left | t_{a_j} \right |$，$H_i$ 为 $t$ 的哈希。不难发现他们都可以在线性时间内求出。

要求拼接字符串前 $x$ 个字符的哈希，找到最小的 $p$ 使得 $L_p \ge x$。令 $r=x-L_{p-1}$，所求的字符串就是由前 $p-1$ 个完整字符串和 $t_{a_p}$ 的前 $r$ 个字符组成。

若哈希函数满足 $H(A+B)=H(A) \times B^{\left | B \right |}+H(B)$，则前缀哈希为 $H_{p-1} \times B^r + H(t_{a_p})$。

## 二分最大匹配长度
如果拼接字符串长度为 $x$ 的前缀存在于 Trie 中，那么所有更短的前缀也一定存在。

如果长度为 $x$ 的前缀不存在，那么所有更长的前缀也不可能存在。

因此存在单调性，可以二分最大匹配长度。

设最长的 $s_i$ 长度为 $D$，拼接字符串的总长度是 $L$，我们能只需要在 $[1,\min(D,L)]$ 中二分，找到最长的前缀哈希对应记录中的 $sum$ 就是答案。使用两个不同模数的双哈希，将冲突概率降到可以忽略的程度。

## 正确性证明
下面证明算法输出的答案等于题目要求的值。

设查询拼接出的字符串为 $u$，其能够在 Trie 上匹配的最长前缀长度为 $d$，对应结点为 $v_d$。

对于任意的 $1 \le j \le d$，字符串 $s_i$ 的第 $j$ 位对 $LCP(u,s_i)$ 贡献是 $1$，当且仅当 $s_i$ 的前 $j$ 个字符等于 $u$ 的前 $j$ 个字符，也就是 $s_i$ 经过 Tire 路径上的节点 $v_j$。

经过节点 $v_j$ 的字符串数量为 $cnt_{v_j}$，因此所有的字符串在第 $j$ 位产生的总贡献就是 $cnt_{v_j}$。

于是答案就是 $\sum_{i=1}^{d} cnt_{v_i}=sum_{v_d}$。

我们的算法通过二分，找到了最大的存在于 Trie 中的查询字符串前缀长度。由于 Trie 中一个节点对应一个前缀，该长度恰好为 $d$，找到的哈希对应节点恰好为 $v_d$，最终输出 $sum_{v_d}$，所以这个算法是对的。

## 复杂度分析
设 $S=\sum \left | s_i \right |$，$T=\sum \left | t_i \right |$，$K$ 为所有询问的 $k$ 之和。

- 建立 Trie 和 DFS 是 $O(S)$。

- 预处理所有 $t_i$ 是 $O(T)$。

- Trie 哈希排序是 $O(S \log S)$。

- 每次二分进行 $O(\log D)$ 次判断，每次使用 ```lower_bound``` 定位字符串块和查询 Trie 哈希，复杂度是 $O(\log k + \log S)$。

综上所述，总时间复杂度是 $O(S \log S + T +K \log D \log (S+K))$。

空间复杂度是 $O(S+T+K)$。

::::success[code]
```cpp
#include<bits/stdc++.h>
#define rep(i,x,y) for(int i=x;i<=y;++i)
#define dep(i,x,y) for(int i=x;i>=y;--i)
#define int long long
#define N -114514
#define endl '\n'
#define MAX 1145141919810
using namespace std;
const int SIZE=1<<14;
const int MAXN=200050;
const int base1=911382629;
const int mod1=1000000007;
const int base2=3571428571LL;
const int mod2=1000000009;

int pow1[MAXN],pow2[MAXN];

struct Node{
    int son[26];
    int cnt,sum,fa;
    int ha1,ha2;
}tr[MAXN];
int tot;
vector<pair<pair<int,int>,int>> vec;

inline char getc(){
	static char buf[SIZE],*begin=buf,*end=buf;
	if(begin==end){
		begin=buf;
		end=buf+fread(buf,1,SIZE,stdin);
		if(end==buf) return EOF; 
	}
	return *begin++;
}

inline int read(){
	int ret=0,sgn=0,ch=getc();
	while(ch!=EOF && !isdigit(ch))sgn|=ch=='-',ch=getc();
	if(ch==EOF) return 0; 
	while(ch!=EOF && isdigit(ch))ret=ret*10+ch-'0',ch=getc();
	return sgn?-ret:ret;
}

inline string readstr(){
    string res;
    char ch=getc();
    while(ch!=EOF && isspace(ch)) ch=getc();
    while(ch!=EOF && ch>='a'&&ch<='z'){
        res.push_back(ch);
        ch=getc();
    }
    return res;
}

inline void wr(int x){
    if(x<0)putchar('-'),x=-x;
    if(x>9)wr(x/10);
    putchar(x%10+48);
}
inline void write(int x){
	wr(x);putchar('\n');
}

inline void pre_pow(){
    pow1[0]=1; pow2[0]=1;
    rep(i,1,MAXN-1){
        pow1[i]=pow1[i-1]*base1%mod1;
        pow2[i]=pow2[i-1]*base2%mod2;
    }
}

inline void insert(string &s){
    int u=1;
    int h1=0,h2=0;
    for(char c:s){
        int now=c-'a';
        if(!tr[u].son[now]) tr[u].son[now]=++tot,tr[tot].fa=u;
        u=tr[u].son[now];
        h1=(h1*base1+c)%mod1;
        h2=(h2*base2+c)%mod2;
        tr[u].cnt++;
        tr[u].ha1=h1;
        tr[u].ha2=h2;
    }
}

void dfs(int u){
    tr[u].sum=tr[tr[u].fa].sum+tr[u].cnt;
    if(u!=1) vec.emplace_back(make_pair(tr[u].ha1,tr[u].ha2),tr[u].sum);
    rep(i,0,25) if(tr[u].son[i]) dfs(tr[u].son[i]);
}

struct Tstr{
    string s;
    vector<int> h1,h2;
}t[MAXN];

inline pair<int,int> get_hash(vector<int> &a,vector<int> &L,vector<pair<int,int> > &H,int x){
    int p=lower_bound(L.begin(),L.end(),x)-L.begin();
    int r=x-(p?L[p-1]:0);
    int res1=0,res2=0;
    if(p){
        res1=H[p-1].first*pow1[r]%mod1;
        res2=H[p-1].second*pow2[r]%mod2;
    }
    res1=(res1+t[a[p]].h1[r-1])%mod1;
    res2=(res2+t[a[p]].h2[r-1])%mod2;
    return {res1,res2};
}

signed main(){
	// freopen("lcp.in","r",stdin);
	// freopen("lcp.out","w",stdout);
	//ios::sync_with_stdio(0);
	//cin.tie(0);cout.tie(0);
	//mt19937 Rand(time(0));
    tot=1;
    pre_pow();
    int n=read();
    int maxs=0;
    rep(i,1,n){
        string s=readstr();
        maxs=max(maxs,(int)s.size());
        insert(s);
    }
    dfs(1);
    sort(vec.begin(),vec.end());
    int m=read();
    rep(i,1,m){
        t[i].s=readstr();
        int len=t[i].s.size();
        t[i].h1.resize(len);
        t[i].h2.resize(len);
        int h1=0,h2=0;
        rep(j,0,len-1){
            char c=t[i].s[j];
            h1=(h1*base1+c)%mod1;
            h2=(h2*base2+c)%mod2;
            t[i].h1[j]=h1;
            t[i].h2[j]=h2;
        }
    }
    int q=read();
    while(q--){
        int k=read();
        vector<int> a(k);
        rep(i,0,k-1) a[i]=read();
        vector<int> L(k);
        vector<pair<int,int>> H(k);
        L[0]=t[a[0]].s.size();
        H[0]={t[a[0]].h1.back(),t[a[0]].h2.back()};
        rep(i,1,k-1){
            L[i]=L[i-1]+t[a[i]].s.size();
            int len=t[a[i]].s.size();
            int h1=H[i-1].first*pow1[len]%mod1;
            int h2=H[i-1].second*pow2[len]%mod2;
            h1=(h1+t[a[i]].h1.back())%mod1;
            h2=(h2+t[a[i]].h2.back())%mod2;
            H[i]={h1,h2};
        }
        int total=L.back();
        int l=1,r=min(maxs,total),ans=0;
        while(l<=r){
            int mid=(l+r)>>1;
            auto ha=get_hash(a,L,H,mid);
            auto it=lower_bound(vec.begin(),vec.end(),make_pair(ha,0LL));
            if(it!=vec.end() && it->first==ha){
                ans=it->second;
                l=mid+1;
            }else r=mid-1;
        }
        write(ans);
    }
	return 0;
}
```
::::
