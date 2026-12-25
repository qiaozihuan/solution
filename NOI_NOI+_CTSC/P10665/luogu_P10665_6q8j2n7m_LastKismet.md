# Sol
直接删不好操作吧，考虑转化为连边。但是强制在线，因此无法逆转时间。

考虑这是个平面图，考虑转对偶图，不难发现现在可以连边了。

删除一条边时，就把其隔开的两面连起来即可。当两个点不连通，那么在对偶图上，其中一点周围已经绕成了一个环。这个用连通性判一下即可，并查集解决。

# Code

```cpp
const int N=1500*1500+5;

int n,k;
int fa[N];
inline void init(int n){rep(i,0,n)fa[i]=i;}
inline int find(int x){if(fa[x]!=x)fa[x]=find(fa[x]);return fa[x];}
inline void merge(int a,int b){fa[find(a)]=find(b);}
inline bool same(int a,int b){return find(a)==find(b);}

inline int id(int x,int y){
    if(x<1||x>n-1||y<1||y>n-1)return 0;
    return (x-1)*(n-1)+y;
}

inline void Main(){
    read(n,k);
    init((n-1)*(n-1));
    int ans=0;
    rep(i,1,k){
        int a,b,d,e;char c,f;read(a,b,c,d,e,f);
        auto solve=[&](int x,int y,char c){
            int a,b;
            if(c=='N')a=id(x-1,y),b=id(x,y);
            else a=id(x,y-1),b=id(x,y);
            ans=same(a,b);
            put(ans?"NIE":"TAK");
            merge(a,b);
        };
        if(ans)solve(d,e,f);
        else solve(a,b,c);
    }
}
```
