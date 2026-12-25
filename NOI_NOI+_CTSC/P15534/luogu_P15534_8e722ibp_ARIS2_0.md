### $O(n\log^2 n)$

主播主播我只会暴力树剖，有没有能 $O(n\log^2 n)$ 飞过去的做法？

有的兄弟有的。

首先先树剖用一个 $\log$ 的代价转化为区间问题。官方题解说 Subtask 4 可以使用主席树，但是这个常数也太倒闭了，我们需要一点更优美的做法。

考虑倍增，设 $f_{j,i,0/1}$ 为，从 $i$ 向右出发，经过了**恰好 $2^j$ 次有效交易**，而且**从 $i$ 离开时携带的商品为 $a_i/b_i$ 时**，最后到达的地方，以及手里的商品是到达的地方的 $a$ 还是 $b$。

考虑如何处理出这个倍增数组，即如何求出 $f_{0,i,0/1}$。发现其意义等价于区间 $(i,n]$ 第一个出现 $a_i/b_i$ 的位置，在对应颜色的 `vector` 内二分即可。

考虑询问。对于询问 $(l,r,x)$ 表示求经过 $[l,r]$ 后 $x$ 会变成多少，先求出区间 $[l,r]$ 第一个出现 $x$ 的地方 $id$，然后从大到小枚举 $j$，从 $f_{j,id,0/1}$ 开始倍增跳即可。

询问一个区间复杂度 $O(\log n)$，加上树剖，总复杂度 $O(n\log^2 n)$（视 $n,q$ 同阶）。

注意加上树剖以后会有反向经过区间的情况，再反着求一个倍增数组即可。

代码在最下面。

### $O(n\log n)$

来写点正经的。

首先你需要发现这个询问是可差分的，具体而言，令 $l=\operatorname{lca}(x,y)$，则询问 $(x,y)$ 等价于询问 $(x,l)$ 加上询问 $(p,y)$，其中 $p$ 是 $l$ 在 $y$ 方向上的儿子；而询问 $(x,l)$ 又等价于询问 $(x,1)$ 加上询问 $(1,fa_l)$，询问 $(p,y)$ 等价于询问 $(l,1)$ 加上询问 $(1,y)$。这个是对的是因为询问 $(x,y)$ 会被紧接而来的询问 $(y,x)$ 完全抵消。

这样我们把一个询问拆成了四个起点或终点为根的询问。

对于起点为根的询问，离线下来，跑两遍 DFS 模拟即可（因为有的询问要知道上个询问的答案）；对于终点为根的询问把 $O(n\log^2 n)$ 做法中的倍增改成树上倍增即可。

时间复杂度 $O(n\log n)$，代码没写。

### $O(n\log^2 n)$ Code

最大点 4.35s。

```cpp
#include<bits/stdc++.h>
using namespace std;
using pii=pair<int,int>;
#define fi first
#define se second
#define mp make_pair
template<class T>
inline void operator += (vector<T>&a,const T &b){a.emplace_back(b);}
namespace FastIO{
    class FastI{
        static constexpr size_t SIZE=1<<23;
        unsigned char buf[SIZE];size_t p;
    public:
        FastI():p(0){fread(buf+p,1,SIZE-p,stdin);}
        inline void flush(){
            memmove(buf,buf+p,SIZE-p),fread(buf+SIZE-p,1,p,stdin),p=0;
        }
        inline FastI & operator >> (char &str){
            str=getch();while(isspace(str))str=getch();return *this;
        }
        template<class T>inline FastI & operator >> (T &x){
            x=0;p+32>=SIZE?flush():void();
            bool flag=false;
            for(;!isdigit(buf[p]);++p)flag=buf[p]=='-';
            if(flag)for(;isdigit(buf[p]);++p)x=x*10-buf[p]+48;
            else for(;isdigit(buf[p]);++p)x=x*10+buf[p]-48;
            return *this;
        }
        inline char getch(){return buf[p++];}
    };
    class FastO{
        static const size_t SIZE=1<<23;
        unsigned char buf[SIZE];size_t p;
    public:
        FastO():p(0){}
        ~ FastO(){fwrite(buf,1,p,stdout);}
        #define flush (fwrite(buf,1,p,stdout),p=0)
        template<class T>
        inline FastO & operator << (T x){
            unsigned short len=0;
			bool f=x<0;
            p+8>=SIZE?flush:0;
            if(f){buf[p++]=45;do buf[p+len]=(unsigned char)(-(x%10)+48),x/=10,++len;while(x);}
            else{do buf[p+len]=(unsigned char)(x%10+48),x/=10,++len;while(x);}
            for(unsigned short i=0,j=len-1;i<j;++i,--j)swap(buf[p+i],buf[p+j]);
			p+=len;
            return *this;
        }
        inline FastO & operator << (char x){putch(x);return *this;}
        inline void putch(char ch){p+32>=SIZE?flush:0;buf[p++]=ch;}
    };
}
FastIO::FastI fin;
FastIO::FastO fout;
#define cin fin
#define cout fout
namespace ARIS2_0{
    constexpr int maxn=1e6+10,logV=20;
    int a[maxn],b[maxn],sca[maxn],scb[maxn];
    vector<int>e[maxn],v[maxn];
    int size[maxn],dep[maxn],wc[maxn],fa[maxn];
    void dfs1(int x){
        size[x]=1;
        for(int y:v[x]){
            if(y!=fa[x]){
                fa[y]=x;
                dep[y]=dep[x]+1;
                dfs1(y);
                size[x]+=size[y];
                if(size[y]>size[wc[x]])wc[x]=y;
            }
        }
    }
    int top[maxn],p[maxn],d[maxn],tot=0;
    void dfs2(int x,int val){
        top[x]=val;
        d[p[x]=++tot]=x;
        if(wc[x])dfs2(wc[x],val);
        for(int y:v[x]){
            if(y!=wc[x] and y!=fa[x])dfs2(y,y);
        }
    }
    int fir(int l,int r,int x){
        if(l>r)return 0;
        auto it1=lower_bound(e[x].begin(),e[x].end(),l);
        if(it1==e[x].end() or (*it1)>r)return 0;
        return *it1;
    }
    int las(int l,int r,int x){
        if(l>r)return 0;
        auto it2=upper_bound(e[x].begin(),e[x].end(),r);
        if(it2==e[x].begin() or *(--it2)<l)return 0;
        return *it2;
    }
    int up[maxn][2],down[maxn][2];
    pii LCA(int x,int y){
        while(top[x]!=top[y]){
            if(dep[top[x]]<dep[top[y]])y=fa[top[y]];
            else x=fa[top[x]];
        }
        return mp(x,y);
    }
    pii f1[logV][maxn][2],f2[logV][maxn][2];
    int check1(int l,int r,int x){
        int id=fir(l,r,x);
        if(id){
            if(x==a[id])x=b[id];
            else x=a[id];
            int Base=(b[id]==x),pos=__lg(r-id+1);
            for(int j=pos;j>=0;j--){
                if(!f1[j][id][Base].fi or f1[j][id][Base].fi>r)continue;
                x=f1[j][id][Base].se?b[f1[j][id][Base].fi]:a[f1[j][id][Base].fi];
                pii it=f1[j][id][Base];
                id=it.fi;
                Base=it.se;
            }
        }
        return x;
    }
    int check2(int l,int r,int x){
        int id=las(l,r,x);
        if(id){
            if(x==a[id])x=b[id];
            else x=a[id];
            int Base=(b[id]==x),pos=__lg(id-l+1);
            for(int j=pos;j>=0;j--){
                if(!f2[j][id][Base].fi or f2[j][id][Base].fi<l)continue;
                x=f2[j][id][Base].se?b[f2[j][id][Base].fi]:a[f2[j][id][Base].fi];
                pii it=f2[j][id][Base];
                id=it.fi;
                Base=it.se;
            }
        }
        return x;
    }
	void solve(){
		int n,q;cin>>n>>q;
        for(int i=1;i<=n;i++)cin>>sca[i];
        for(int i=1;i<=n;i++)cin>>scb[i];
        for(int i=1,x,y;i<n;i++){
            cin>>x>>y;
            v[x]+=y;
            v[y]+=x;
        }
        dfs1(1);
        dfs2(1,1);
        for(int i=1;i<=n;i++){
            a[i]=sca[d[i]],b[i]=scb[d[i]];
        }
        for(int i=1;i<=n;i++){
            e[a[i]]+=i;
            e[b[i]]+=i;
        }
        for(int x=1;x<=n;x++){
            if(x==top[x]){
                int y=x;
                while(wc[y])y=wc[y];
                for(int T=p[x];T<=p[y];T++){
                    int id=fir(T+1,p[y],a[T]);
                    if(id)f1[0][T][0]=mp(id,a[T]==a[id]);
                    id=fir(T+1,p[y],b[T]);
                    if(id)f1[0][T][1]=mp(id,b[T]==a[id]);
                }
                for(int T=p[y];T>=p[x];T--){
                    int id=las(p[x],T-1,a[T]);
                    if(id)f2[0][T][0]=mp(id,a[T]==a[id]);
                    id=las(p[x],T-1,b[T]);
                    if(id)f2[0][T][1]=mp(id,b[T]==a[id]);
                }
            }
        }
        for(int j=1;(1<<j)<=n;j++){
            for(int i=1;i<=n;i++){
                f1[j][i][0]=f1[j-1][f1[j-1][i][0].fi][f1[j-1][i][0].se];
                f2[j][i][0]=f2[j-1][f2[j-1][i][0].fi][f2[j-1][i][0].se];
                f1[j][i][1]=f1[j-1][f1[j-1][i][1].fi][f1[j-1][i][1].se];
                f2[j][i][1]=f2[j-1][f2[j-1][i][1].fi][f2[j-1][i][1].se];
            }
        }
        while(q--){
            int x,y,val;cin>>x>>y>>val;
            if(x>n){
                cout<<x<<'\n';
                continue;
            }
            auto[px,py]=LCA(x,y);
            while(x!=px){
                val=check2(p[top[x]],p[x],val);
                x=fa[top[x]];
            }
            if(dep[px]<dep[py]){
                val=check1(p[px],p[py],val);
            }
            else val=check2(p[py],p[px],val);
            vector<int>pr;
            pr+=y;
            while(y!=py)y=fa[top[y]],pr+=y;
            reverse(pr.begin(),pr.end());
            for(int i=0;i<(int)(pr.size())-1;i++){
                val=check1(p[top[pr[i+1]]],p[pr[i+1]],val);
            }
            cout<<val<<'\n';
        }
	}
}
signed main(){
	int T=1;
	while(T--)ARIS2_0::solve();
	return 0;
}
/*
g++ -std=c++14 -Wall -Wextra -Wshadow -Wconversion
*/
```
