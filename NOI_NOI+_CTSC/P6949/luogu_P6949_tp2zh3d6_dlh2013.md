这是一篇 bitset 做法的题解。\
读入是比较麻烦的，可以使用 `getline` 或 `getchar` 乱搞一下。这里我将每一行的点错位存储，也就是将奇数行的点下标设为 $2k-1$，将偶数行下标设为 $2k$。这样对后续操作有一些帮助。\
首先三角形有正着的和倒着的，我们可以扫两遍。下面以从上到下为例。\
如果某条边存在，我们称这条边的状态为 $1$，否则为 $0$，设 $L_{i,j}$ 为点 $(i,j)$ 左上方向的边的状态；设 $R_{i,j}$ 为点 $(i,j)$ 右上方向的边的状态。\
对于点 $(i,j)$，设 $l_{i,j}$ 为向左上方向延伸最多有 $l_{i,j}$ 条边全为 $1$，$r_{i,j}$ 为向右上方向延伸最多有 $r_{i,j}$ 条边全为 $1$。$up_{i,j,k}$ 为上方第 $k$ 行中，从左上方延伸 $k$ 格和右上方延伸 $k$ 格中间的边状态是否全部为 $1$。比如：\
![p6949.png](https://cdn.luogu.com.cn/upload/image_hosting/h10kk95r.webp)\
图中红色的点的 $l$ 为 $3$，$r$ 为 $0$，$up$ 为 $\{1,0,0\}$。\
可以得到：
$$
l_{i,j}= \begin{cases} 
0 & L_{i,j}=0 \\
l_{i-1,j-1}+1 & L_{i,j}=1 \\
\end{cases}
$$
$$
r_{i,j}= \begin{cases} 
0 & R_{i,j}=0 \\
r_{i-1,j+1}+1 & R_{i,j}=1 \\
\end{cases} 
$$
$$
up_{i,j}=up_{i-1,j-1} \operatorname{and} up_{i-1,j+1}
$$
其中 $\operatorname{and}$ 表示按位与。\
然后发现某个点的贡献就是 $up$ 数组中，前 $\min \{l,r\}$ 个数中 $1$ 的个数，直接统计或转移是 $O(r^2c)$ 的。\
我们可以使用 bitset 处理 $up$，设 $$val=\min \{ l_{i,j},r_{i,j} \}$$，点的贡献可以表示成 $up_{i,j} \operatorname{and} pre_{val}$ 中 $1$ 的个数，复杂度就可以除以一个 $w$。其中 $pre_i$ 为预处理好的前 $i$ 位全为 $1$ 的 bitset。\
最后再倒着扫一遍就行了，中间可以用滚动数组优化。复杂度 $O(\dfrac{r^2c}{w})$。
:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

//#define int long long
#define ll long long
#define pii pair<int,int>
#define Int __int128
#define fi first
#define se second

const int N=3010,M=6010;
ll ans;
int n,m,L[2][M],R[2][M];
bitset<N> up[2][M],pre[N];
bitset<M> a[N],l[N],r[N];

int read(){
	int x=0,f=1;
	char c=getchar();
	while(!isdigit(c)){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(isdigit(c)){
		x=(x<<3)+(x<<1)+(c^48);
		c=getchar();
	}
	return x*f;
}

void Read(){
	n=read(),m=read();
	for(int i=1;i<n;i++){
		char c;
		if(i&1){
			int j=0,nw;
			while(1){
				++j;
				nw=(j+3)/4;
				c=getchar();
				if(c=='\n')break;
				if(c=='-')a[i][nw*2-1]=1;
			}
			j=0;
			while(1){
				++j;
				nw=(j+3)/4;
				c=getchar();
				if(c==char(92)){
					l[i+1][nw*2]=1;
				}
				if(c=='/'){
					r[i+1][nw*2]=1;
				}
				if(c=='\n')break;
			}
		}else{
			int j=0,nw;
			while(1){
				++j;
				nw=j/4;
				c=getchar();
				if(c=='\n')break;
				if(c=='-')a[i][nw*2]=1;
			}
			j=0;
			while(1){
				++j;
				nw=j/4;
				c=getchar();
				if(c==char(92)){
					l[i+1][nw*2+1]=1;
				}
				if(c=='/'){
					r[i+1][nw*2+1]=1;
				}
				if(c=='\n')break;
			}
		}
	}
	char c;
	int nw;
	if(n&1){
		for(int j=1;j<=4*((m+1)/2-1)+1;j++){
			nw=(j+3)/4;
			c=getchar();
			if(c=='-')a[n][nw*2-1]=1;
		}
	}else{
		for(int j=1;j<=4*(m/2-1)+3;j++){
			nw=j/4;
			c=getchar();
			if(c=='-')a[n][nw*2]=1;
		}
	}
}

int main(){
	Read();
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++)pre[i][j]=1;
	}
	int nw=0;
	for(int i=2;i<=n;i++){
		for(int j=1;j<=m;j++){
			if(((i&1)&&(j&1)==0)||((i&1)==0&&(j&1)))continue;
			if(l[i][j])L[nw][j]=L[nw^1][j-1]+1;
			else L[nw][j]=0;
			if(r[i][j])R[nw][j]=R[nw^1][j+1]+1;
			else R[nw][j]=0;
			up[nw][j]=(up[nw^1][j-1]&up[nw^1][j+1])<<1;
			up[nw][j][0]=a[i-1][j-1];
			ans+=(pre[min(L[nw][j],R[nw][j])]&up[nw][j]).count();
		}
		nw^=1;
	}
	nw=0;
	for(int i=1;i<=m;i++){
		L[0][i]=0;
		R[0][i]=0;
		up[0][i].reset();
		L[1][i]=0;
		R[1][i]=0;
		up[1][i].reset();
	}
	for(int i=1;i<=n;i++){
		for(int j=1;j<=m;j++){
			r[i][j]=l[i+1][j+1];
			l[i][j]=r[i+1][j-1];
		}
	}
	for(int i=n-1;i>=1;i--){
		for(int j=1;j<=m;j++){
			if(((i&1)&&(j&1)==0)||((i&1)==0&&(j&1)))continue;
			if(l[i][j])L[nw][j]=L[nw^1][j-1]+1;
			else L[nw][j]=0;
			if(r[i][j])R[nw][j]=R[nw^1][j+1]+1;
			else R[nw][j]=0;
			up[nw][j]=(up[nw^1][j-1]&up[nw^1][j+1])<<1;
			up[nw][j][0]=a[i+1][j-1];
			ans+=(pre[min(L[nw][j],R[nw][j])]&up[nw][j]).count();
		}
		nw^=1;
	}
	cout<<ans<<"\n";

	return 0;
}
```
:::
读入可能有些丑。\
感谢管理员的审核。
