有意思的技巧，写一个题解。

看到异或相关内容，考虑放在 Trie 上做。那么单点修改和查全局异或都比较好做。想想 $+1$ 这个操作有什么性质。

我们发现，给一个数 $+1$ 相当于把二进制下这个数最后的一段 $1$ 和最后一个 $0$ 反转（$0$ 变成 $1$，$1$ 变成 $0$）。我们将每个数从低到高存到 Trie 里，那么这个反转操作相当于交换最右链的两个儿子。我们存一下子树异或和，以及子树大小就可以更新节点信息了。

```cpp
#include<bits/stdc++.h>
#ifndef __linux__
#define gc getchar
#define pc putchar
#else
#define gc getchar_unlocked
#define pc putchar_unlocked
#endif
#define ll long long
#define i128 __int128
#define ull unsigned long long
#define ui unsigned int
#define pii pair<int,int>
#define pll pair<ll,ll>
#define pull pair<ull,ull>
#define db double
#define ld long double
#define fi first
#define se second
#define rep(i,a,b) for(int i=a;i<=b;++i)
#define per(i,a,b) for(int i=a;i>=b;--i)
#define debug(x) cerr<<#x<<'='<<x<<'\n'
using namespace std;
namespace IO{
    template<typename T>
    inline void read(T &x){
        x=0;bool f=1;
        char c=gc();
        while(c<'0'||c>'9'){if(c=='-')f=0;c=gc();}
        while(c>='0'&&c<='9') x=(x<<1)+(x<<3)+(c^48),c=gc();
        x=f?x:-x;
    }
    template<typename T>
    void write(T x){
        if(x<0) pc('-'),x=-x;
        if(x>9) write(x/10);
        pc(x%10+'0');
    }
    inline void read(char &x){while(isspace(x=gc()));}
    inline void read(string &x){
        x.clear();
        char c=gc();
        while(isspace(c)&&c!=EOF) c=gc();
        while(!isspace(c)&&c!=EOF) x.push_back(c),c=gc();
    }
    inline void write(char x){pc(x);}
    inline void write(string x){for(auto c:x) pc(c);}
};using namespace IO;
const int N=2e6+5;
int n,q,tot,tag;
int a[N],ch[N][2],s[N],cnt[N],fa[N];
inline void pushup(int u){
    s[u]=0;
    if(ch[u][0]) s[u]=s[ch[u][0]];
    if(ch[u][1]) s[u]^=s[ch[u][1]];
    s[u]<<=1;
    if(ch[u][1]&&(cnt[ch[u][1]]&1)) s[u]|=1;
}
inline void ins(int x,int k){
    int u=0;
    rep(i,0,18){
        int c=(x>>i&1);
        if(!ch[u][c]) ch[u][c]=++tot,fa[tot]=u;
        cnt[u]+=k,u=ch[u][c];
    }
    while(u) u=fa[u],pushup(u);
}
inline void add(int u){
    if(ch[u][1]) add(ch[u][1]);
    swap(ch[u][0],ch[u][1]);
    pushup(u);
}
signed main(){
    read(n),read(q);
    rep(i,1,n) read(a[i]),ins(a[i],1);
    while(q--){
        int op;read(op);
        if(!op){
            int x,p;
            read(x),read(p);
            ins(a[x]+tag,-1);
            a[x]=p-tag,ins(p,1);
        }else if(op==1){
            ++tag,add(0);
        }else{
            write(s[0]),pc('\n');
        }
    }
    return 0;
}
```
