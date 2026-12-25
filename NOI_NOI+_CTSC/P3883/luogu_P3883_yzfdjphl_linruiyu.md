AC 自动机模板题，不会 AC 自动机的可以去[模板题](https://www.luogu.com.cn/problem/P3796)学一下。

回到本题，这个题目可以把每一个系列的操作压成一个字符串，放在 Trie 树上，建一个 AC 自动机，然后把一系列操作压成一个字符串，去 AC 自动机上查一下就好了，字符集有 $24$ 个数，其他就没什么了，只用在判断完以后按顺序输出名字就好了。
```cpp
#include<bits/stdc++.h>
// #define int long long
#define up(i,x,y) for(register int i=x;i<=y;i=-~i)
#define dn(i,y,x) for(register int i=y;i>=x;i--)
#define mst(x,y) memset(x,y,sizeof x)
#define D(x) cout<<#x<<": "<<x<<endl;
#define DE(x) cout<<#x<<": "<<x<<" ";
#define MAXSIZE 1<<21
// #define faster 1
#define pl p<<1
#define pr p<<1|1
using namespace std;
namespace lry{
	char buf[MAXSIZE],*p1=buf,*p2=buf;
	char pbuf[MAXSIZE],*pp=pbuf;
	inline int gc(){
		#if faster
			return p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++;
		#else
			return getchar();
		#endif
	}
	inline void pc(const char &c){
		#if faster
			if(pp-pbuf==MAXSIZE) fwrite(pbuf,1,MAXSIZE,stdout),pp=pbuf;*pp++=c;
		#else
			putchar(c);
		#endif
	}
	inline bool blank(const char x){return !(x^32)||!(x^10)||!(x^13)||!(x^9);}
	inline void read(double &rdx){double t=0;int x=0,s=0,f=1;char c;do c=gc();while(!isdigit(c)&&c!='-'&&c!='.');if (c=='-')f=-1,c=gc();while(isdigit(c)&&c!='.')x=(c^48)+(x<<1)+(x<<3),c=gc();if(c=='.')c=gc();else{rdx=x*f;return;}while(c>='0'&&c<='9')t=t*10+(c^48),s=-~s,c=gc();while(s--)t/=10;rdx=(x+t)*f;}
	inline void read(string &x){x="";char a=gc();for(;blank(a)&&(a^-1);a=gc());for(;!blank(a)&&(a^-1);a=gc())x+=a;}
	inline void read(char &x){char a=gc();for(;blank(a)&&(a^-1);a=gc());if(!blank(a)&&(a^-1))x=gc();}
	inline void read(int &x){int ret=0,f=0;char ch=gc();while(!isdigit(ch)){if(ch=='-')f=1;ch=gc();}while(isdigit(ch)){ret=(ret<<1)+(ret<<3)+(ch^48);ch=gc();}x=(f?-ret:ret);}
	template<typename t,typename ...T> inline void read(t &x,T&...y){read(x),read(y...);}
	inline void write(int x){if(x<0)pc('-'),x=-x;if(x>9)write(x/10);pc(x%10+48);}
	inline void write(const char *x){fputs(x,stdout);}
	inline void write(const string &x){fputs(x.c_str(),stdout);}
	inline void writeln(int x){write(x),pc('\n');}
	inline void writetr(int x){write(x),pc(' ');}
	inline void writeln(string x){write(x),pc('\n');}
	inline void writetr(string x){write(x),pc(' ');}
	template<typename t,typename ...T> inline void write(t x,T...y){write(x),write(y...);}
}
using namespace lry;
constexpr int N=2000+10,M=800000+10,B=26,inf=0x3f3f3f3f3f3f3f3f;
int n,m,tot,cnt;
int flag[M];
int len[N];
int tr[M][B];
string nam[N],st[N];
vector<int> vc[N]; 
int mp[128];
int fail[M];
inline void init(){
	mp['K']=++cnt; mp['Q']=++cnt; mp['B']=++cnt; mp['N']=++cnt; mp['R']=++cnt; mp['P']=++cnt; mp['x']=++cnt;
	mp[0]=++cnt;
	for(int i='1';i<='8';i++) mp[i]=++cnt;
	for(int i='a';i<='h';i++) mp[i]=++cnt;
}
inline void insert(int idx){
	string x=st[idx];
	int now=0;
	for(int i=0;i<x.size();i++){
		if(!tr[now][mp[x[i]]]) tr[now][mp[x[i]]]=++tot;
		now=tr[now][mp[x[i]]];
	}
	flag[now]=idx;
}
inline void build(){
	int now=0;
	queue<int> q;
	for(int i=1;i<=cnt;i++){
		if(tr[now][i]) q.push(tr[now][i]),fail[tr[now][i]]=0;
	}
	while(!q.empty()){
		int x=q.front(); q.pop();
		for(int i=1;i<=cnt;i++){
			if(!tr[x][i]) tr[x][i]=tr[fail[x]][i];
			else{
				fail[tr[x][i]]=tr[fail[x]][i];
				q.push(tr[x][i]);
			}
		}
	}
}
string t;
bool vis[N];
inline void match(string s){
	int now=0;
	for(int i=0;i<s.size();i++){
		now=tr[now][mp[s[i]]];
		for(int j=now;j;j=fail[j]){
			if(flag[j]) vis[flag[j]]=1;
		}
	}
}
signed main(){
	init();
	cin>>n>>m;
	for(int i=1;i<=n;i++){
		cin>>len[i];
		getline(cin,nam[i]);
		getline(cin,nam[i]);
//		cout<<nam[i]<<endl;
		for(int j=1;j<=len[i];j++){
			string s; cin>>s;
			st[i]+=s;
		}
		insert(i);
	}
	build();
	for(int i=1;i<=m;i++){
		string s; cin>>s;
		t+=s;
	}
	match(t);
	for(int i=1;i<=n;i++) if(vis[i]) writeln(nam[i]);
	#if faster
		fwrite(pbuf,1,pp-pbuf,stdout);
		pp=pbuf;
	#endif
	return 0;
}
```
