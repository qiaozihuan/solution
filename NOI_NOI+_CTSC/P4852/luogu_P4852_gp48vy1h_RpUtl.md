简单题。记 $k=n\times c+m$。

一定是连续单抽和连续连抽交替出现，设 $f_{i,j,0/1}$ 表示抽走了 $1\sim i$ 张卡，连抽了 $j$ 次，第 $i$ 张卡是单抽/连抽抽走的。不难得到转移式子：

$$f_{i,j,0}=\max(f_{i-c,j-1,0},f_{i-c,j-1})+a_{i-c+1}$$

$$f_{i,j,1}=\max_{i-d\le k\le i-1}(f_{k,j,0}+s_i-s_k)$$

其中 $s_i$ 表示前缀和。复杂度为 $O(nmk)$。

不难发现瓶颈在于第二类转移，直接用单调队列优化得到 $O(nk)$。

由于我写的比较丑陋，空间正好超了一点，所以简单卡了一下。

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=2e5+10;
const int inf=1e9;
int st;
int n,m,c,d,sum,f[N][41][2],s[N],a[N],ans[N],top,q[41][N],l[41],r[41];
int ed;
inline void cmax(int &u,int v){u=max(u,v);}
struct sta{
	int i;short j;bool k;
	sta(){}
	sta(int i,int j,bool k):i(i),j(j),k(k){}
}g[N][41][2],x;
int val(int i,int j){return f[i][j][0]-s[i];}
void dfs(int i,int j,int k){
	if(!i&&!j&&!k)return;
	x=g[i][j][k];
	if(x.j!=j)ans[++top]=i-c+1;
	dfs(x.i,x.j,x.k);return;
}
int main(){
	scanf("%d %d %d %d",&n,&m,&c,&d);sum=n*c+m;
	for(int i=1;i<=sum;i++){
		scanf("%d",a+i);
		s[i]=a[i]+s[i-1];
	}
	for(int i=0;i<=sum;i++){
		for(int j=0;j<=n;j++){
			f[i][j][0]=f[i][j][1]=-inf;
		}
	}
	f[0][0][0]=0;
	for(int i=1;i<=n;i++){
		l[i]=r[i]=1,q[i][1]=0;
	}
	for(int i=1;i<=sum;i++){
		for(int j=0;j<=n;j++){
			if(i>=c&&j){
				if(f[i-c][j-1][1]+a[i-c+1]>f[i][j][0]){
					f[i][j][0]=f[i-c][j-1][1]+a[i-c+1];
					g[i][j][0]=sta(i-c,j-1,1);
				}
				if(f[i-c][j-1][0]+a[i-c+1]>f[i][j][0]){
					f[i][j][0]=f[i-c][j-1][0]+a[i-c+1];
					g[i][j][0]=sta(i-c,j-1,0);
				}
			}
			while(l[j]<=r[j]&&i-q[j][l[j]]>d)l[j]++;
			int k=q[j][l[j]];
			if(f[k][j][0]+s[i]-s[k]>f[i][j][1]){
				f[i][j][1]=f[k][j][0]+s[i]-s[k];
				g[i][j][1]=sta(k,j,0);
			}
			while(l[j]<=r[j]&&val(i,j)>=val(q[j][r[j]],j))r[j]--;
			q[j][++r[j]]=i;
		}
	}
	printf("%d\n",max(f[sum][n][1],f[sum][n][0]));
	dfs(sum,n,(f[sum][n][1]>f[sum][n][0]));
	while(top)printf("%d ",ans[top--]);
	return 0;
}
```

如有错误，请指出。
