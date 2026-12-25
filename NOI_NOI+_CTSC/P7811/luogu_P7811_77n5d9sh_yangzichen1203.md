根号好题。

看到取模，想到根号分治，那么 $k\le\sqrt V$ 的部分就解决了，$k>\sqrt V$ 的部分就只有 $\sqrt V$ 个询问，数值从大到小扫，每次做区间最小值即可。使用 $O(\sqrt n)-O(1)$ 的单点修改，区间最小值分块来平衡一下时间复杂度。

时间复杂度：$O(n\sqrt n+n\sqrt V)$。

空间复杂度：$O(n)$。

:::success[Code]
```cpp
#include<bits/stdc++.h>
#define For(i,j,k) for(int i=(j);i<=(k);i++)
#define dFor(i,j,k) for(int i=(j);i>=(k);i--)
using namespace std;
struct IO {
#define MAXSIZE (1 << 21)
#define isdigit(x) (x >= '0' && x <= '9')
    char buf[MAXSIZE], *p1, *p2;
    char pbuf[MAXSIZE], *pp;
    IO() : p1(buf), p2(buf), pp(pbuf) {}

    ~IO() { fwrite(pbuf, 1, pp - pbuf, stdout); }
    char gc() {
        if (p1 == p2) p2 = (p1 = buf) + fread(buf, 1, MAXSIZE, stdin);
        return p1 == p2 ? ' ' : *p1++;
    }

    void read(int &x) {
        bool neg = false;
        x = 0;
        char ch = gc();
        for (; !isdigit(ch); ch = gc())
            if (ch == '-') neg = true;
        if (neg)
            for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
        else
            for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
    }
    void read(long long &x) {
        bool neg = false;
        x = 0;
        char ch = gc();
        for (; !isdigit(ch); ch = gc())
            if (ch == '-') neg = true;
        if (neg)
            for (; isdigit(ch); ch = gc()) x = x * 10 + ('0' - ch);
        else
            for (; isdigit(ch); ch = gc()) x = x * 10 + (ch - '0');
    }

    void read(char *s) {
        char ch = gc();
        for (; isspace(ch); ch = gc());
        for (; !isspace(ch); ch = gc()) *s++ = ch;
        *s = 0;
    }

    void read(char &c) { for (c = gc(); isspace(c); c = gc()); }

    void push(const char &c) {
        if (pp - pbuf == MAXSIZE) fwrite(pbuf, 1, MAXSIZE, stdout), pp = pbuf;
        *pp++ = c;
    }

    void write(int x) {
        bool neg = false;
        if (x < 0) {
            neg = true;
            push('-');
        }
        static int sta[40];
        int top = 0;
        do {
            sta[top++] = x % 10;
            x /= 10;
        } while (x);
        if (neg)
            while (top) push('0' - sta[--top]);
        else
            while (top) push('0' + sta[--top]);
    }

    void write(int x, char lastChar) { write(x), push(lastChar); }
} io;
#define N 300000
#define V 100000
#define B 300
#define SZ 550
#define MAXM 10
#define MAXN (N+5)
#define MAXBS (N/SZ+5)
#define MAXB (B+5)
#define MAXV (V+5)
#define inf (1<<30)
int n,m,a[MAXN];
int l[MAXN],r[MAXN],k[MAXN],ans[MAXN];
int b[MAXN];
namespace Block{
    int n,sz,bs,L[MAXBS],R[MAXBS],id[MAXN];
    int pre[MAXN],suf[MAXN];
    int f[MAXM][MAXBS],lg[MAXBS];
    inline int min(int x,int y){
        return x<y?x:y;
    }
    void init(int _n){
        n=_n;
        sz=SZ;
        bs=(n+sz-1)/sz;
        For(i,1,bs){
            L[i]=(i-1)*sz+1;
            R[i]=min(i*sz,n);
            For(j,L[i],R[i]){
                id[j]=i;
            }
        }
        For(i,2,bs){
            lg[i]=lg[i>>1]+1;
        }
        For(i,0,lg[bs]){
            For(j,1,bs-(1<<i)+1){
                f[i][j]=inf;
            }
        }
        For(i,1,n){
            pre[i]=suf[i]=inf;
        }
    }
    int Max[MAXBS];
    void build(){
        For(i,1,bs){
            Max[i]=inf;
            For(j,L[i],R[i]){
                Max[i]=min(Max[i],b[j]);
            }
        }
    }
    inline int qmax(int l,int r){
        if(id[l]==id[r]){
            int ans=inf;
            For(i,l,r){
                ans=min(ans,b[i]);
            }
            return ans;
        }
        int ans=inf;
        For(i,l,R[id[l]]){
            ans=min(ans,b[i]);
        }
        For(i,L[id[r]],r){
            ans=min(ans,b[i]);
        }
        For(i,id[l]+1,id[r]-1){
            ans=min(ans,Max[i]);
        }
        return ans;
    }
    void add(int x,int k){
        int y=id[x];
        For(i,0,lg[bs]){
            For(j,max(1,y-(1<<i)+1),min(y,bs-(1<<i)+1)){
                f[i][j]=min(f[i][j],k);
            }
        }
        For(i,x,R[y]){
            pre[i]=min(pre[i],k);
        }
        dFor(i,x,L[y]){
            suf[i]=min(suf[i],k);
        }
    }
    inline int query(int l,int r){
        int bl=id[l]+1,br=id[r]-1;
        int ans=inf;
        if(bl<=br){
            int k=lg[br-bl+1];
            ans=min(f[k][bl],f[k][br-(1<<k)+1]);
        }
        return min(ans,min(suf[l],pre[r]));
    }
}
bool vis[MAXN];
vector<int> pos[MAXV];
struct Que{
    int l,r,id;
};
vector<Que> v[MAXB];
int now[MAXN];
int main(){
    io.read(n);io.read(m);
    For(i,1,n){
        io.read(a[i]);
        pos[a[i]].push_back(i);
    }
    For(i,1,m){
        io.read(l[i]);io.read(r[i]);io.read(k[i]);
        ans[i]=inf;
        if(k[i]<=B){
            v[k[i]].push_back({l[i],r[i],i});
            vis[i]=1;
        }
    }
    Block::init(n);
    For(i,1,B){
        if(v[i].empty()) continue;
        For(j,1,n){
            b[j]=a[j]%i;
        }
        Block::build();
        for(auto [l,r,id]:v[i]){
            ans[id]=Block::qmax(l,r);
        }
    }
    For(i,1,m){
        if(vis[i]) continue;
        if(r[i]-l[i]+1<=1000){
            For(j,l[i],r[i]){
                ans[i]=min(ans[i],a[j]%k[i]);
            }
            vis[i]=1;
        }
    }
    dFor(x,V/B,0){
        int L=x*B,R=min(V,(x+1)*B-1);
        For(i,L,R){
            v[i-L].clear();
        }
        For(i,1,m){
            if(vis[i]) continue;
            now[i]=(L+k[i]-1)/k[i]*k[i];
            if(now[i]<=R){
                v[now[i]-L].push_back({l[i],r[i],i});
            }
        }
        dFor(i,R,L){
            for(int x:pos[i]){
                Block::add(x,a[x]);
            }
            for(auto [l,r,id]:v[i-L]){
                ans[id]=min(ans[id],Block::query(l,r)-now[id]);
            }
        }
    }
    For(i,1,m){
        io.write(ans[i],'\n');
    }
    return 0;
}
```

:::
