刚刚学完 LCT，也就能做点板子题了。

注意到颜色总数只有最多只有 10 种，所以考虑对每一种颜色开一棵 LCT。

修改点权就是暴力在每一种颜色的 LCT 上修改。

修改颜色，你可以哈希一下一条边的两个端点然后把这条边的颜色存在数组里面。首先判断存不存在。若存在，检查一下修改度数之后满不满足条件一。然后再调用 findroot 函数检查满不满足条件二。

查询路径在对应颜色的 LCT 上查询即可。

时间复杂度 $O(n \log n)$。

代码：

```cpp
//Sa~ka~na~
#include<bits/stdc++.h>
#include<ext/pb_ds/assoc_container.hpp>
#include<ext/pb_ds/hash_policy.hpp>
#define pii pair<int,int>
#define pb push_back 
#define eb emplace_back
#define rep(i,a,b) for (int i=(a);i<=(b);i++) 
#define Rep(i,a,b) for (int i=(a);i>=(b);i--)
#define grep(i,a,b) for (auto i : a[b]) 
using namespace std;
using namespace __gnu_pbds;
namespace fast_IO {
	#define IOSIZE 100000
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
const int N=2e5+10;
const int M=1e4+10;

int n,m,e[N];
string s;
struct LCT {
    struct node {
        int ch[2],fa,val,maxx,tag;
        #define ch(u,op) t[u].ch[op]
        #define fa(u) t[u].fa
        #define val(u) t[u].val
        #define maxx(u) t[u].maxx
        #define tag(u) t[u].tag
    }t[M];
    inline void push_up(int u) {
        maxx(u)=val(u);
        maxx(u)=max({maxx(u),maxx(ch(u,0)),maxx(ch(u,1))});
        return ;
    }
    inline bool isroot(int u) {
        return (!(ch(fa(u),0)==u or ch(fa(u),1)==u));
    }
    inline void rotate(int x) {
        int y=fa(x),z=fa(y);
        int op=(ch(y,1)==x);
        int son=ch(x,op^1);
        if (!isroot(y)) ch(z,ch(z,1)==y)=x;
        ch(y,op)=son,ch(x,op^1)=y;
        fa(y)=x,fa(x)=z,fa(son)=y;
        push_up(y),push_up(x);
        return ;
    }
    inline void Rev(int x) {
        tag(x)^=1;
        swap(ch(x,0),ch(x,1));
        return ;
    }
    inline void push_down(int x) {
        if (!tag(x)) return ;
        Rev(ch(x,0)),Rev(ch(x,1));
        tag(x)=0;
        return ;
    }
    inline void Alldown(int x) {
        if (!isroot(x)) Alldown(fa(x));
        push_down(x);
        return ;
    }
    inline void splay(int x) {
        Alldown(x);
        while (!isroot(x)) {
            int y=fa(x),z=fa(y);
            if (!isroot(y)) rotate(((ch(y,1)==x)^(ch(z,1)==y))?x:y);
            rotate(x);
        }
        return ;
    }
    inline void Access(int x) {
        int lst=0;
        while (x) {
            splay(x);
            ch(x,1)=lst,lst=x;
            push_up(x);
            x=fa(x);
        }
        return ;
    }
    inline void Makeroot(int x) {
        Access(x),splay(x),Rev(x);
        return ;
    }
    inline int findroot(int x) {
        Access(x),splay(x);
        while (ch(x,0)) x=ch(x,0);
        splay(x);
        return x;
    }
    inline bool Link(int x,int y) {
        Makeroot(x);
        if (findroot(y)==x) return false;
        fa(x)=y; 
        return true;
    }
    inline void Cut(int x,int y) {
        Makeroot(x),Access(y),splay(y);
        if (ch(x,1) or ch(y,0)!=x) return ;
        fa(x)=ch(y,0)=0,push_up(y);
        return ;
    }
    inline void modify(int x,int val) {
        Makeroot(x);
        val(x)=maxx(x)=val;
        return push_up(x);
    }
    inline int query(int x,int y) {
        if (findroot(x)!=findroot(y)) return -1;
        Makeroot(x),Access(y),splay(y);
        return maxx(y);
    }
}col[15];
int C,q,vis[M][15];
gp_hash_table<int,int> p;
inline int idx(int u,int v) {
    int a=min(u,v),b=max(u,v);
    return a*n+b;
}
signed main() {
	cin>>n>>m>>C>>q;
    rep(i,1,n) {
        int x;cin>>x;
        rep(j,1,C) col[j].val(i)=col[j].maxx(i)=x;
    }
    rep(i,1,m) {
        int u,v,op;cin>>u>>v>>op;op++;
        p[idx(u,v)]=op;
        vis[u][op]++,vis[v][op]++;
        col[op].Link(u,v);
    }
    while (q--) {
        int op,u,v,val;
        cin>>op;
        if (op==0) {
            cin>>u>>val;
            rep(i,1,C) col[i].modify(u,val);
        }
        else if (op==1) {
            cin>>u>>v>>val;val++;
            if (!p[idx(u,v)]) cout<<"No such edge."<<endl;
            else {
                if (p[idx(u,v)]==val) {
                    cout<<"Success."<<endl;
                    continue;
                }
                if (vis[u][val]==2 or vis[v][val]==2) {
                    cout<<"Error 1."<<endl;
                    continue;
                }
                bool link=col[val].Link(u,v);
                if (!link) {
                    cout<<"Error 2."<<endl;
                    continue;
                }
                vis[u][val]++,vis[v][val]++;
                int lst=p[idx(u,v)];
                vis[u][lst]--,vis[v][lst]--;
                p[idx(u,v)]=val;
                col[lst].Cut(u,v);
                cout<<"Success."<<endl;
            }
        }
        else {
            cin>>val>>u>>v;val++;
            cout<<col[val].query(u,v)<<endl;
        }
    }
	return (0-0);
} 
```
