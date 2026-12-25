手玩一下可以发现，合法的充要条件是：

- 所有车的位置有偏序关系；
- 如果相邻两列都有车，则这两个车一定位于相邻的两行；
- 如果相邻两行都有车，则这两个者一定位于相邻的两列。

单调增和单调减等价，考虑所有车的位置单调增怎么做。

设 $f_{i,j,0/1}$ 表示考虑到第 $i$ 列，此前最靠下的车位于第 $j$ 行，第 $i$ 列没有 / 有车的方案数。$f_{i,j,1} \leftarrow f_{i-1,j-1,1}+\sum\limits_{k=0}^{j-2} f_{i-1,k,0}$，$f_{i,j,0} \leftarrow f_{i-1,j,1}+f_{i-1,j,0}$。特殊处理一下边界条件即可。

```c++
const int N=3005,mod=1e9+7;
int n,m,a[N][N],f[2][N][2],sum[N],ans;
string s;
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
int ad(int a,int b){
	a+=b;
	if(a>=mod) a-=mod;
	return a;
}
void solve(){
	cin>>n>>m,ans=0;
	for(int i=1;i<=n;i++){
		cin>>s;
		for(int j=1;j<=m;j++) a[j][i]=s[j-1]-'0';
	}
	swap(n,m);
	memset(f,0,sizeof f);
	f[0][0][0]=1;
	for(int i=1;i<=n;i++){
		int t=i&1;
		for(int j=0;j<=m;j++) f[t][j][0]=f[t][j][1]=0;
		sum[0]=0;
		for(int j=0;j<=m;j++) sum[j+1]=ad(sum[j],f[t^1][j][0]);
		sum[0]=f[t^1][0][0];
		for(int j=0;j<=m;j++){
			if(j&&a[i][j]) add(f[t][j][1],f[t^1][j-1][1]);
			if(j&&a[i][j]) add(f[t][j][1],sum[j-1]);
			add(f[t][j][0],f[t^1][j][0]);
			add(f[t][j][0],f[t^1][j][1]);
		}
	}
	for(int j=0;j<=m;j++) add(ans,f[n&1][j][1]),add(ans,f[n&1][j][0]);
	memset(f,0,sizeof f);
	f[(n&1)^1][0][0]=1;
	for(int i=n;i>=1;i--){
		int t=i&1;
		for(int j=0;j<=m;j++) f[t][j][0]=f[t][j][1]=0;
		sum[0]=0;
		for(int j=0;j<=m;j++) sum[j+1]=ad(sum[j],f[t^1][j][0]);
		sum[0]=f[t^1][0][0];
		for(int j=0;j<=m;j++){
			if(j&&a[i][j]) add(f[t][j][1],f[t^1][j-1][1]);
			if(j&&a[i][j]) add(f[t][j][1],sum[j-1]);
			add(f[t][j][0],f[t^1][j][0]);
			add(f[t][j][0],f[t^1][j][1]);
		}
	}
	for(int j=0;j<=m;j++) add(ans,f[1][j][1]),add(ans,f[1][j][0]);
	for(int i=1;i<=n;i++) for(int j=1;j<=m;j++) add(ans,mod-a[i][j]);
	cout<<ad(ans,mod-1)<<endl;
}
```
