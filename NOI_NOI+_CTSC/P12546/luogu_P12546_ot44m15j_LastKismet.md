# Sol
考虑这个条件相当于啥呢。$b_{i+1}-b_i\ge b_i-b_{i-1}$。于是只需判断是否存在一种排列方式是下凸壳即可。

考虑将 $a$ 升序排序，那么每加入一个值，只可能在已有序列两侧加入。

有 DP $f(i,j,k)$ 表示填了 $i$ 个左右差值为 $j,k$ 是否可行。但值域太大，可以写作 $f(i,l_1,l_2,r_1,r_2)$ 表示左右两侧最外面的点和次外面的点提供差值。然后发现 $i=\max(l_1,r_1)$，于是可以省略第一维做到 $O(n^4)$。

发现，$l_1,r_1$ 中有一个必然为 $i$，同理剩下仨数里两边两个有一个必然为 $i-1$，于是可以写作 $f(i,0/1,j,k)$ 表示钦定 $i$ 在最左侧，$i-1$ 是剩下序列里的最左侧还是最右侧，剩下俩数是 $j,k$ 是否可行。于是我们做到了 $O(n^3)$。

发现答案只有 $0/1$，bitset 不太可能，考虑换维。令 $k$ 在序列上在 $j$ 左侧，则当 $i,0/1,j$ 一定时，$k$ 越大越优。于是 $f(i,0/1,j)$ 表示此状态下 $k$ 的最大值。应该是 $O(n^2)$ 的，还要优化。

发现状态只有三种：
$$
(i,i-1,k,j)\\
(i,k,i-2,i-1)\\
(i,i-2,k,i-1)
$$
对于后两种，我们同样地杀掉 $j$，$f(i,0/1)$ 表示 $i-2$ 在左侧、右侧时最大的 $k$，即可 $O(n)$ 解决。考虑第一种怎么搞。

观察该状态向后的转移，对于 $i+1,i$ 同侧的合法转移，原有的 $(k,j)$ 全部保留。不同侧转移，需要 $a_i-a_j\ge a_j-a_k\Leftrightarrow a_i\ge 2a_j-a_k$，$k'=j$，考虑维护所有 $(2a_j-a_k,j)$，于是相当于每次查一个前缀 $\max$。写点啥 $O(n\log n)$ 维护即可。
# Code
```cpp
const int N=3e5+5;

int n;
ll a[N];
int f[2][2];
map<ll,int> g;
inline void insert(ll x,int y){
    auto it=g.lower_bound(x);
    while(it!=g.end()){
        if(it->sec>y)
            if(it->fir>x)break;
            else return;
        g.erase(it++);
    }g[x]=y;
}
inline int query(ll x){
    auto it=g.upper_bound(x);
    if(it==g.begin())return 0;
    else return (--it)->sec;
}

inline void Main(){
	cin>>n;
    rep(i,1,n)cin>>a[i];
    sort(a+1,a+1+n);
    g.clear();memset(f,0,sizeof f);
    int dt=0;
    if(a[1]-a[3]<=a[2]-a[1])f[dt][1]=1;
    if(a[2]-a[3]<=a[1]-a[2])insert(a[1],1);
    repl(i,3,n){
        f[dt^1][0]=0,f[dt^1][1]=query(a[i+1]);
        if(a[i]-a[i+1]>a[i-1]-a[i])g.clear();
        if(f[dt][0]&&a[i]-a[i+1]<=a[i-2]-a[i])insert(2*a[i-1]-a[f[dt][0]],i-1);
        if(f[dt][0]&&a[i-1]-a[i+1]<=a[f[dt][0]]-a[i-1])chmax(f[dt^1][0],i-2);
        if(f[dt][1]&&a[i]-a[i+1]<=a[f[dt][1]]-a[i])insert(2*a[i-1]-a[i-2],i-1);
        if(f[dt][1]&&a[i-1]-a[i+1]<=a[i-2]-a[i-1])chmax(f[dt^1][0],f[dt][1]);
        dt^=1;
    }
    put(g.size()||f[dt][0]||f[dt][1]?"YES":"NO");
}
```
