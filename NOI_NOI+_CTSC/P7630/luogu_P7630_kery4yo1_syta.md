[传送门](https://www.luogu.com.cn/problem/P7630)

其实是比较板的根号分治（虽然我不会就是了。

直接暴力转移的复杂度是 $O(Tn^2)$ ，无法通过，但是注意到 $n$ 比较小，所以二进制压位 。

首先可以将每一行压成一个数，这样转移只需要左右移动 OR 起来，最后 AND 上这一行可以停留的位置即可。

于是现在问题就变成了怎么处理出 $x$ 时刻，$i$ 行的可以停留情况。

现在有 $n^2$ 个位置，对于大于 $7$ 的元素暴力跳倍数存下来即可，否则我们考虑在每一个时刻 $x$ 枚举前 $7$ 个数是否为 $x$ 的因数，对于每一行 OR 一下就行了。

这题略卡空间，可以将时刻劈成两份，跑到后一半的时候暴力重构，循环利用这个数组。

```cpp
const int N=30,M=5e5+5;
int n,m,v,sx,sy;
int bl=7;
int a[N][N];
int cn[M][N],p[10][N],dp[2][N];
pii s[M];
int main(){
	scanf("%d%d%d%d",&n,&m,&sx,&sy);
	v=m/2+1;
	for(int i=0;i<n;i++){
		for(int j=0;j<n;j++){
			int x;
			scanf("%d",&x);
			if(x<=bl) p[x][i]|=(1<<j);
			else for(int k=0;k<=v;k+=x) cn[k][i]|=(1<<j);
			a[i][j]=x;
		}
	}
	int cur=0,pre=1;
	dp[cur][sx-1]=1<<(sy-1);
	for(int i=1,nw=1;i<=m;i++,nw++){
		swap(cur,pre);
		for(int j=1;j<=bl;j++){
			if(i%j!=0) continue;
			for(int k=0;k<n;k++) cn[nw][k]|=p[j][k];
		}
		for(int j=0;j<n;j++){
			if(j>=1){
				dp[cur][j-1]|=dp[pre][j]<<2;
				dp[cur][j-1]|=dp[pre][j]>>2;
			}if(j>=2){
				dp[cur][j-2]|=dp[pre][j]<<1;
				dp[cur][j-2]|=dp[pre][j]>>1;
			}if(j<n-1){
				dp[cur][j+1]|=dp[pre][j]<<2;
				dp[cur][j+1]|=dp[pre][j]>>2;				
			}if(j<n-2){
				dp[cur][j+2]|=dp[pre][j]<<1;
				dp[cur][j+2]|=dp[pre][j]>>1;				
			}
		}
		for(int j=0;j<n;j++) dp[cur][j]&=cn[nw][j],dp[pre][j]=0;
		if(nw==v){
			for(int j=0;j<=v;j++) for(int k=0;k<n;k++) cn[j][k]=0;
			for(int l=0;l<n;l++){
				for(int j=0;j<n;j++){
					int x=a[l][j];
					if(x>bl) for(int k=(v/x+1)*x;k<=m;k+=x) cn[k-v][l]|=(1<<j);
				}
			}			
			nw=0;
		}
	}
	int tp=0;
	for(int i=0;i<n;i++)
		for(int j=0;j<n;j++)
			if((dp[cur][i]>>j)&1) s[++tp]={i+1,j+1};
	printf("%d\n",tp);
	sort(s+1,s+tp+1);
	for(int i=1;i<=tp;i++) printf("%d %d\n",s[i].fi,s[i].se);
	return 0;
}
```
