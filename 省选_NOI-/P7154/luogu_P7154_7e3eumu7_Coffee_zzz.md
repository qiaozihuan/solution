为了区分「等待被匹配」和「没有被匹配」，在本文中，若一个奶牛 / 牛棚没有被匹配，则称它被扔掉了。

首先分析一下极大匹配的性质：

- 如果存在一个奶牛 $i$ 被扔掉了，那么所有满足 $s_i \le t_j$ 的牛棚 $j$ 必须被匹配；
- 如果存在一个牛棚 $j$ 被扔掉了，那么所有满足 $s_i \le t_j$ 的奶牛 $i$ 必须被匹配。

于是考虑把所有 $s_i$ 和 $t_j$ 都扔进数组 $a$ 里，将数组 $a$ 排序（若 $s_i=t_j$ 则 $s_i$ 在前）之后做一个 dp：设 $f_{i,j,0/1}$ 表示考虑到 $a_i$，在此之前有 $j$ 个奶牛正在等待被匹配，且之前有 / 没有被扔掉的奶牛；注意这 $j$ 个奶牛必须在之后被全部匹配。

对于转移方程，考虑分类讨论：

- 若 $a_{i+1}$ 为奶牛（即 $a_{i+1}$ 属于 $s$）：
   - $f_{i+1,j+1,0} \leftarrow f_{i+1,j+1,0}+f_{i,j,0}$（保留该奶牛）；
   - $f_{i+1,j,0} \leftarrow f_{i+1,j,0}+f_{i,j,0}$（扔掉该奶牛）；
   - $f_{i+1,j+1,1} \leftarrow f_{i+1,j+1,1}+f_{i,j,1}$（保留该奶牛）；
   - $f_{i+1,j,0}\leftarrow f_{i+1,j,0}+f_{i,j,1}$（扔掉该奶牛）。
- 若 $a_{i+1}$ 为牛棚（即 $a_{i+1}$ 属于 $t$）：
   - $f_{i+1,j-1,0} \leftarrow f_{i+1,j-1,0}+j\times f_{i,j,0}$（选择一个奶牛进行匹配）；
   - $f_{i+1,j-1,1} \leftarrow f_{i+1,j-1,1}+j\times f_{i,j,1}$（选择一个奶牛进行匹配）；
   - $f_{i+1,j,1}\leftarrow f_{i+1,j,1}+f_{i,j,1}$（扔掉该牛棚）。

答案即为 $f_{2n,0,0}+f_{2n,0,1}$。时间复杂度 $\mathcal O(n^2)$。

```c++
const int N=3005,mod=1e9+7;
int n,m,f[N<<1][N][2];
pii p[N<<1];
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
void solve(){
	cin>>n,m=n+n;
	for(int i=1;i<=n;i++) cin>>p[i].fi,p[i].se=0;
	for(int i=1;i<=n;i++) cin>>p[i+n].fi,p[i+n].se=1;
	sort(p+1,p+1+m);
	f[0][0][1]=1;
	for(int i=0;i<m;i++){
		for(int j=0;j<=min(n,i);j++){
			if(p[i+1].se==0){
				add(f[i+1][j+1][0],f[i][j][0]);
				add(f[i+1][j][0],f[i][j][0]);
				add(f[i+1][j+1][1],f[i][j][1]);
				add(f[i+1][j][0],f[i][j][1]);
			}
			else{
				add(f[i+1][j-1][0],1ll*j*f[i][j][0]%mod);
				add(f[i+1][j-1][1],1ll*j*f[i][j][1]%mod);
				add(f[i+1][j][1],f[i][j][1]);
			}
		}
	}
	cout<<(f[m][0][0]+f[m][0][1])%mod<<endl;
}
```
