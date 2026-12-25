超级搞笑题，看完题解不笑的你是这个。

假设四个顶点上，一个顶点的值小于相邻两个顶点的值，那么我们称这样的顶点是关键的。

发现一个事情，合法的方案只有一个关键顶点，不合法方案有两个。

于是统计关键顶点个数即可，这部分随便维护，时间复杂度 $O(n^2)$。
::::info[code]
```
const int N=1505,M=N*N,inf=1e9+7;
int n,m,T;
int a[N][N];
int x[M],y[M];
int cr[N],cc[N];
int main(){
    n=read();
    for(int i=1;i<=n;i++)for(int j=1;j<=n;j++){
        int t=read();
        a[i][j]=t; x[t]=i,y[t]=j;
    }
    ll tot=1ll*n*(n-1)/2*n*(n-1)/2;
    ll ans=-tot;
    for(int i=n*n;i>=1;i--){
        int _x=x[i],_y=y[i];
        ans+=1ll*cr[_x]*cc[_y];
        cr[_x]++,cc[_y]++;
    }
    printf("%lld\n",tot-ans);
    return 0;
}
//  Think twice,code once
```
::::
