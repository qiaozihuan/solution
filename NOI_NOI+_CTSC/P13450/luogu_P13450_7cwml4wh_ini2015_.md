随机跳题跳到的，超级困难题。

考虑一个经典 trick，我们考虑把一个填充方案对应到 $|\sum|-1$ 条轮廓线上，具体来说，我们考虑把所有分隔颜色 $i$ 和 $i+1$ 的归类到第 $i$ 条轮廓线中，这样我们可以对轮廓线进行 dp。

具体地，我们把轮廓线状压下来，记 $f_{i,j}$ 为第 $i$ 条轮廓线状态为 $j$ 时的方案数，然后考虑转移，$i\rightarrow i+1$ 时，对于一条轮廓线，我们需要找到所有没有超过这条轮廓线的 $k$，求出 $\sum_{k}f_{i,k}$，暴力求这个东西是 $O(|\sum|n\binom{2n}{n}^2)$ 的，期望得分 10 pts。

你考虑轮廓线其实对应到一个单调不降的序列，两条轮廓线形成偏序关系就等价于每一位的大小关系都相同。对于这个东西，我们考虑高维前缀和，每次按位转移，这个东西我们用位运算来精细实现，可以做到单次转移时间复杂度 $O(n\binom {2n}{n})$，于是我们总的复杂度就是 $O(|\sum|n\binom {2n}{n})$，其中 $|\sum|=26$。

感觉并不简单吧。
```
const int N=11,S=1<<20,mod=10007,M=2e5;
int n,m,T;
int a[N][N];
int id[S],idx;
int f[S],g[S],w[M][N],q[M][N];
#define popc(x) __builtin_popcount((x))
void solve(int Testid){
	n=read(),m=read();
	for(int i=1;i<=n;i++)for(int j=1;j<=m;j++)a[i][j]=getc()-'a'+1;
    idx=0; for(int i=(1<<(n+m))-1;i;i--)if(popc(i)==n)id[++idx]=i;
	for(int _=1;_<=idx;_++)f[id[_]]=0;
    for(int _=1;_<=idx;_++){
		int it=0,ih=0;
		for(int j=0;j<n+m;j++){
			if(id[_]>>j&1)ih++;
			else q[_][++it]=ih,w[_][it]=(id[_]>>(j+1)&1)?((1<<j)*3):0;
		}
	}
	f[id[1]]=1;
	for(int i=25;i;i--){
		for(int j=m;j;j--)for(int _=1;_<=idx;_++)if(w[_][j])(f[id[_]^w[_][j]]+=f[id[_]])%=mod;
		int mx[N],mn[N];
		for(int j=1;j<=m;j++)mx[j]=0;
		for(int j=1;j<=m;j++)mn[j]=n;
		for(int j=1;j<=n;j++)for(int k=1;k<=m;k++)if(a[j][k]!='.'-'a'+1){
			if(a[j][k]>=i+1)chkmax(mx[k],n-j+1);
			if(a[j][k]<=i  )chkmin(mn[k],n-j);
		}
		for(int _=1;_<=idx;_++)for(int j=1;j<=m;j++)if(q[_][j]>mn[j])f[id[_]]=0;
		for(int _=1;_<=idx;_++)for(int j=1;j<=m;j++)if(q[_][j]<mx[j])f[id[_]]=0;
	}
	int ans=0;
	for(int _=1;_<=idx;_++)(ans+=f[id[_]])%=mod;
	printf("Case #%d: %d\n",Testid,ans);
}
int main(){
	T=read();
	for(int __=1;__<=T;__++)solve(__);
}
```
