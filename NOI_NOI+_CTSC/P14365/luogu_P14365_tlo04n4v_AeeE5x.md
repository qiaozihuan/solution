## 前言

两个数据结构板子怼一块是什么题。

## Solution

首先你发现题目要求的是根到点的链上的逆序对数。

如果只是这样其实是非常难做的，但是你注意到求完逆序对数之后，还要把这条链推平。

所以我们考虑颜色段均摊的技巧。

---

具体地，先对整棵树离线下来重剖。因为根到点是不好处理的，我们转化成点到根路径上的**顺序对**数。

跳链顶的过程中，使用树状数组求一遍顺序对就可以了。注意处理值的数量这一信息。

别忘了撤销操作，以及遍历完 ODT 之后推平。

---

每个值域连续段被创建后，只会被遍历一次，之后就被删除了。

单次遍历的复杂度是 $O(\log n)$，故这一部分复杂度均摊 $O(n\log n)$，算上重剖，复杂度是 $O(n\log^2 n)$。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
using namespace std;

class BinaryIndexTree{
    private:
        int n;
        vector<int> v;

    public:
        BinaryIndexTree(int _n=0):n(_n),v(_n+1,0){}
        void reset(int _n=0){*this=BinaryIndexTree(_n);}

        void modify(int x,int w){while(x<=n) v[x]+=w,x+=(x&-x);}
        int query(int x){
            int res=0;
            while(x) res+=v[x],x-=(x&-x);
            return res;
        }
        int query(int l,int r){return query(r)-query(l-1);}
};

template <typename Tp> class ChthollyTree{
    private:
        struct node{
            int l,r;
            mutable Tp v;
            bool operator<(const node&_Q)const{return l<_Q.l;}
        };
        set<node> odt;

        auto merge(typename set<node>::iterator it){
            if(it!=odt.begin()) {
                auto itl=it;itl--;
                if((itl->v)==(it->v)){
                    node nw=(node){itl->l,it->r,it->v};
                    odt.erase(itl);
                    odt.erase(it);
                    it=odt.insert(nw).first;
                }
            }
            if(it!=odt.end()){
                auto itr=it;itr++;
                if(itr!=odt.end()&&(itr->v)==(it->v)) {
                    node nw=(node){it->l,itr->r,it->v};
                    odt.erase(it);
                    odt.erase(itr);
                    it=odt.insert(nw).first;
                }
            }
            return it;
        }

    public:
        ChthollyTree(int _l=0,int _r=0,Tp _v=Tp()){odt.clear(),odt.insert((node){_l,_r,_v});}
        void reset(int _l=0,int _r=0,Tp _v=Tp()){*this=ChthollyTree(_l,_r,_v);}

        auto split(int x){
            if(x>odt.rbegin()->r) return odt.end();
            auto it=odt.upper_bound((node){x,0,0});it--;
            if(it->l==x) return it;
            node nl=(node){it->l,x-1,it->v};
            node nr=(node){x,it->r,it->v};
            odt.erase(it);
            odt.insert(nl);
            return odt.insert(nr).first;
        }

        void assign(int l,int r,Tp v){
            auto itr=split(r+1),itl=split(l);
            odt.erase(itl,itr);
            merge(odt.insert((node){l,r,v}).first);
        }

        vector<pair<Tp,int> > query(int l,int r){
            vector<pair<Tp,int> > res;
            auto itr=split(r+1),itl=split(l);
            for(auto it=itl;it!=itr;it++) res.push_back({it->v,it->r-it->l+1});
            return res;
        }
        
        Tp query(int x){
            auto it=odt.upper_bound((node){x,0,0});it--;
            return it->v;
        }
};

struct discrete{
    vector<int> v;
    void insert(int x){v.push_back(x);}
    void init(){sort(v.begin(),v.end()),v.erase(unique(v.begin(),v.end()),v.end());}
    int getid(int x){return lower_bound(v.begin(),v.end(),x)-v.begin()+1;}
    int getori(int x){return v[x-1];}
    void clear(){v.clear();}
    int size(){return (int)v.size();}
};

struct Graph{
    struct edge{int to,nxt;}e[100010];
    int head[100010],ecnt;

    Graph():ecnt(0){}
    void clear(int l,int r){for(int i=l;i<=r;i++) head[i]=0;ecnt=0;}
    inline void addedge(int x,int y){e[++ecnt]={y,head[x]},head[x]=ecnt;}
    vector<int> operator[](int x){
        vector<int> ans;
        for(int i=head[x];i;i=e[i].nxt) ans.push_back(e[i].to);
        return ans;
    }
};

int n;
int a[100010];

Graph g;
BinaryIndexTree bit;
ChthollyTree<int> odt;
discrete lsh;

struct edges{
    int x,y;
}e[100010];

int fa[100010],son[100010],siz[100010],dep[100010];
void dfs1(int x,int p=0){
    fa[x]=p,son[x]=0,siz[x]=1,dep[x]=dep[p]+1;
    for(int y:g[x]){
        dfs1(y,x);
        siz[x]+=siz[y];
        if(siz[y]>siz[son[x]]) son[x]=y;
    }
}

int top[100010],dfn[100010],rnk[100010],dfn_cnt;
void dfs2(int x,int p){
    top[x]=p,dfn[x]=++dfn_cnt,rnk[dfn_cnt]=x;
    if(son[x]) dfs2(son[x],p);
    for(int y:g[x]) if(y!=son[x]) dfs2(y,y);
}

long long modify(int x,int nv){
    long long ans=0;

    vector<pair<int,int> > hist;
    while(x){
        vector<pair<int,int> > v=odt.query(dfn[top[x]],dfn[x]);
        odt.assign(dfn[top[x]],dfn[x],nv);
        reverse(v.begin(),v.end());
        for(auto [val,cnt]:v) ans+=1ll*bit.query(val-1)*cnt,bit.modify(val,cnt),hist.push_back({val,cnt});
        x=fa[top[x]];
    }
    for(auto [val,cnt]:hist) bit.modify(val,-cnt);

    return ans;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i],lsh.insert(a[i]);
    lsh.init();
    for(int i=1;i<=n;i++) a[i]=lsh.getid(a[i]);

    for(int i=1;i<n;i++) cin>>e[i].x>>e[i].y,g.addedge(e[i].x,e[i].y);
    dfs1(1),dfs2(1,1);

    odt.reset(1,n,0);
    for(int i=1;i<=n;i++) odt.assign(dfn[i],dfn[i],a[i]);

    bit.reset(n+1);
    for(int i=1;i<n;i++) cout<<modify(e[i].x,a[e[i].y])<<"\n";
    
    # ifdef KarmaticEnding
    cerr<<"\n\033[1;38;2;234;200;225mUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\033[0m\n";
    # endif
    return 0;
}
```
:::
