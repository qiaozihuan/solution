一开始先询问出深度 $de$。假设已知 $S$ 中点在 $rt$ 子树内，要进行进一步区分。

先求 $rt$ 儿子集合，即 $\{u|u\in S,de_u=de_{rt}+1\}$，需要将其他点区分进儿子对应的子树。

考虑直接询问重儿子之外的儿子的子树信息，则剩下的点属于重儿子子树，这样代价是 $O(n\log n)$ 的。但是不知道重儿子。

考虑在子树内随机一个点并找到其在哪个子树中，直接令那个儿子为重儿子。此时儿子 $x$ 作为重儿子的概率为 $\frac{sz(x)}{sz(rt)-1}$，期望还是对的。具体证明与很多东西类似，故不展开。

:::success[点击查看参考代码]
```cpp
#include<bits/stdc++.h>
#define TIME chrono::duration_cast<chrono::milliseconds>(chrono::high_resolution_clock::now().time_since_epoch()).count()
#define rep(i,l,r) for(int qwp=(r),i=(l);i<=qwp;i++)
#define per(i,r,l) for(int qwp=(l),i=(r);i>=qwp;i--)
#define pb push_back
using namespace std;
namespace ax_by_c{
typedef vector<int> arr;
constexpr int N=5005;
mt19937_64 rng(TIME);inline int RND(int l,int r){return l+rng()%(r-l+1);}
inline int ask1(int u,int v){cout<<"? 1 "<<u<<' '<<v<<endl;int d;cin>>d;return d;}
inline arr ask2(int u){cout<<"? 2 "<<u<<endl;int k;cin>>k;arr d;rep(_,1,k){int x;cin>>x;if(u!=x)d.pb(x);}return d;}
int n,fa[N],de[N],vis[N];
void work(int rt,arr a){
    vis[rt]=rt;if(a.empty())return ;
    arr b;for(auto u:a){if(de[rt]+1==de[u])fa[u]=rt,b.pb(u);vis[u]=rt;}
    int w=a[RND(0,a.size()-1)],k=0,d=n;for(auto u:b){int t=ask1(u,w);if(t<d)d=t,k=u;}
    for(auto u:b)if(u!=k)work(u,ask2(u));
    arr c;for(auto u:a)if(u!=k&&vis[u]==rt)c.pb(u);work(k,c);
}
void main(){
    cin>>n;rep(i,2,n)de[i]=ask1(1,i);
    arr a;rep(i,2,n)a.pb(i);work(1,a);
    cout<<"! ";rep(i,2,n)cout<<fa[i]<<' ';cout<<endl;
}
}
int main(){
    auto _Tst=TIME;
    ax_by_c::main();
    auto _Ted=TIME;
    cerr<<"\nTIME:"<<_Ted-_Tst<<'\n';
    return 0;
}
/*
ulimit -s 131072
g++ -O2 -std=c++14 -static A.cpp -o A.exe
g++ -O2 -std=c++14 -fsanitize=address,leak,undefined A.cpp -o A.exe
./A.exe
*/
```
:::
