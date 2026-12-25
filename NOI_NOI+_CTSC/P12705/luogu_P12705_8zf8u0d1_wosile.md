我们记 $t_{i,j}$ 表示和 $i,j$ 均有连边的点数，那么有四元环当且仅当存在某一个 $t_{i,j}>1$。

对于一次修改而言，显然其只会对 $O(n)$ 个 $t_{i,j}$ 加 $1$ 或减 $1$，这个是方便维护的。那么我们怎么计算初始的 $t$ 呢？

先大力枚举 $u$ 和与它相邻的点 $i,j$，并把 $t_{i,j}$ 增加 $1$。 如果我们已经用时超过两秒，显然此时 $\sum t$ 已经非常的大，那么后面由于一次操作对 $\sum t$ 的影响是 $O(n)$ 的，无论如何操作都有 $\sum t>n^2$，那么一定有一个 $t_{i,j}>1$。所以，超过两秒的时候，全部输出 `Yes` 即可（然而数据里似乎没有这个情况）。

如果没有超过两秒，那么当然没有问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define N 10005 
bitset<N>a[N];
char s[N];
int n,Q;
int U[N],V[N],q[N],len;
int t[N][N],c2=0;
void add(int &x){
    x++;c2+=(x==2);
}
void sub(int &x){
    x--;c2-=(x==1);
}
int main(){
    scanf("%d%d",&n,&Q);
	for(int i=1;i<=n;i++){
		scanf("%s",s);
		for(int j=0;j<n;j++)a[i][j+1]=((s[j>>2]-'0')>>(j&3))&1;
	}
    for(int i=1;i<=n;i++){
        if(clock()/CLOCKS_PER_SEC>=2){
            while(Q--)printf("Yes\n");
            return 0;
        }
        len=0;
        for(int j=1;j<=n;j++)if(a[i][j])q[++len]=j;
        for(int j=1;j<=len;j++)for(int k=1;k<=len;k++)if(j!=k){
            t[q[j]][q[k]]++;
            if(t[q[j]][q[k]]==2)c2++;
        }
    }
    for(int i=1;i<=Q;i++){
        int u,v;
        scanf("%d%d",&u,&v);
        if(u>v)swap(u,v);
        if(a[u][v]){
            a[u][v]=a[v][u]=0;
            for(int j=1;j<=n;j++)if(j!=u && a[v][j])sub(t[u][j]),sub(t[j][u]);
            for(int j=1;j<=n;j++)if(j!=v && a[u][j])sub(t[v][j]),sub(t[j][v]);
        }
        else{
            a[u][v]=a[v][u]=1;
            for(int j=1;j<=n;j++)if(j!=u && a[v][j])add(t[u][j]),add(t[j][u]);
            for(int j=1;j<=n;j++)if(j!=v && a[u][j])add(t[v][j]),add(t[j][v]);
        }
        if(c2)printf("Yes\n");
        else printf("No\n");
    }
    return 0;
}
```
