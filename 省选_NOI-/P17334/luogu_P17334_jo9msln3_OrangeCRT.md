可以考虑将 $p_i\to p_{i+1}$ 建边，会成为一个环。则该方案的 $g$ 值为 $\sum a_it_i$，其中 $t_i$ 为 $p_{j}<i<p_{j+1}$ 的 $j$ 的数量加上 $p_{j+1}<i<p_j$ 的 $j$ 的数量加上 $2$（以 $i$ 为一端的情况）。

为了方便求答案，可以将这个图变成一个无向图，并且计 $r_i$ 为图中一点 $\le i$ 一点 $>i$ 的数量，容易发现 $r_1=r_{n-1}=2$，其余的 $r_i\ge2$，并且相邻 $r_i,r_{i+1}$ 的关系只有如下 $3$ 种：

- $r_i=r_{i+1}$
- $r_i=r_{i+1}+2$
- $r_i=r_{i+1}-2$

容易证明一组合法的 $r$ 能够造出一个合法的环。（其实只需要证明不会出现多个环）

计 $f_{i,j}$ 表示考虑了前 $i$ 个位置，并且 $r_i=j$ 时的最小答案，有如下转移

$$f_{i-1,j}+ja_i\to f_{i,j-2}$$
$$f_{i-1,j}+(j+1)a_i\to f_{i,j}$$
$$f_{i-1,j}+(j+2)a_i\to f_{i,j+2}$$

直接做即可 $O(n^2)$。有用的 $j$ 只有偶数，因此下标的除以 $2$，是闵可夫斯基和的形式，slope trick  维护斜率即可做到 $O(n\log n)$。

赛时只写了 $O(n^2)$ 代码：

```cpp

#include<cstdio>
#include<algorithm>
int n,a[1005];
long long f[1005][2005];
void Main(){
	scanf("%d",&n);
	for(int i=1;i<=n;i++)scanf("%d",&a[i]);
    if(n==1){
        printf("%d\n",a[1]);
        return;
    }
	for(int i=0;i<=n;i++)for(int j=0;j<=n+2;j++)f[i][j]=1e18;
	f[1][2]=2*a[1];
	for(int i=2;i<=n;i++){
		for(int j=2;j<=n;j+=2){
			f[i][j]=std::min(f[i][j],f[i-1][j]+(j+1)*1ll*a[i]);
			f[i][j+2]=std::min(f[i][j+2],f[i-1][j]+(j+2)*1ll*a[i]);
			f[i][j-2]=std::min(f[i][j-2],f[i-1][j]+(j)*1ll*a[i]);
		}
	}
	printf("%lld\n",f[n][0]);
}
int main(){
	int t;
	scanf("%d",&t);
	while(t--)Main();
} 
```
