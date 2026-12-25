似乎之前看到类似的东西都是一堆神秘分裂什么的，一直没搞懂，场上看到比较慌，不过胡出了一个似乎更好写的做法。

有个结论是区间 $\operatorname{mex}$ 在平面上的矩形个数是 $O(n)$ 的，下面是构造性证明。

倒着求，先预处理每个后缀的 $\operatorname{mex}$。维护每个起点的 $\operatorname{mex}$，考虑后面删一个数产生的影响，记 $lst_i=\max\limits_{j<i,a_j=a_i}j$（没有记为 $0$），那么只有 $lst_i$ 之后的 $\operatorname{mex}$ 才会产生影响，实际上就是对 $a_i$ 取 $\min$。由于 $\operatorname{mex}$ 是单调的，直接开颗 ODT 暴力删即可，显然均摊 $O(n)$。对应区间容易求出。

接下来就好做了。对于每个矩形，记左端点在 $[l_1,r_1]$ 内，右端点在 $[l_2,r_2]$ 内，那能产生影响的区间就是 $[l_2-r_1+1,r_2-l_1+1]$，扫一遍就行。

赛时代码：

```cpp
namespace KnownError_{
    constexpr int N = 1e5+5;
    int n,a[N];
    vector<int> ea[N],ed[N];
    void add_rect(int l1,int r1,int l2,int r2,int x){
        ea[l2-r1+1].push_back(x);
        ed[r2-l1+2].push_back(x);
    }
    int cnt[N],mex;
    int pos[N],lst[N];
    struct node{
        mutable int l,r,v,t;
        bool operator<(const node &o)const{
            return l<o.l;
        }
    };
    set<node> se;
    auto split(int pos){
        auto it=se.lower_bound({pos,0,0,0});
        if(it!=se.end()&&it->l==pos)return it;
        --it;
        int l=it->l,r=it->r,v=it->v,t=it->t;
        se.erase(it);
        se.insert({l,pos-1,v,t});
        return se.insert({pos,r,v,t}).first;
    }
    void main(){
        cin>>n;
        rep(i,1,n)cin>>a[i];
        per(i,n,1){
            ++cnt[a[i]];
            while(cnt[mex])++mex;
            se.insert({i,i,mex,n});
        }
        rep(i,1,n){
            lst[i]=pos[a[i]];
            pos[a[i]]=i;
        }
        se.insert({n+1,n+1,-1,-1});
        per(i,n,1){
            auto it=split(i+1);
            if(i<n)add_rect(i+1,i+1,i+1,it->t,it->v);
            it->v=it->t=-1;
            it=split(lst[i]+1);
            int r=lst[i];
            while(it->v>a[i]){
                auto lst=it++;
                add_rect(lst->l,lst->r,i,lst->t,lst->v);
                r=lst->r;
                se.erase(lst);
            }
            if(r>lst[i])se.insert({lst[i]+1,r,a[i],i-1});
        }
        for(auto x:se)
            if(~x.t){
                add_rect(x.l,x.r,1,x.t,x.v);
            }
        set<int> se;
        rep(i,0,n)cnt[i]=0,se.insert(i);
        rep(i,1,n){
            for(auto x:ea[i]){
                if(!cnt[x]++)se.erase(x);
            }
            for(auto x:ed[i]){
                if(!--cnt[x])se.insert(x);
            }
            cout<<*se.begin()<<' ';
        }
        cout<<'\n';
    }
}
```
