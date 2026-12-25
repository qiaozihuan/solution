设袋鼠在时刻 $i$ 时位于 $a_i$。考虑把序列 $a$ 拍到平面直角坐标系上，其中第 $i$ 个点的坐标为 $(i,a_i)$，相邻两个点之间有一条连线，于是题目给出的要求相当于连线都形如先上再下或先下再上。

考虑从小往大依次加入所有 $a_i$。设前 $i-1$ 个点的连线形成了 $j$ 个连续段，则 $a_i$ 可以连接起相邻的两个连续段，共有 $(j-1)$ 种方案，也可以放在空位置且不与任何连续段连接，共有 $(j+1-[a_i \gt s]-[a_i \gt t])$ 种方案。特殊地，若 $a_i=s$ 或 $a_i=t$，则 $a_i$ 的方案唯一，只能放在对应的那一侧。

基于上面的推导，考虑 dp：设 $f_{i,j}$ 表示，考虑前 $i$ 个数的相对大小与连线关系，且此时有 $j$ 个连续段的方案数。初始化 $f_{0,0}=1$，转移考虑分类讨论：

- 若 $i=s$ 或 $i=t$：
  - 在侧边增加一个新的连续段，$f_{i,j+1}\leftarrow f_{i,j+1}+f_{i-1,j}$；
  - 若 $j \gt 0$：在侧边延续一个旧的连续段，$f_{i,j} \leftarrow f_{i,j}+f_{i-1,j}$；
- 若 $i \ne s$ 且 $i \ne t$：
  - 在中间增加一个新的连续段，$f_{i,j+1} \leftarrow f_{i,j+1}+(j+1-[i \gt s]-[i \gt t])\times f_{i-1,j}$；
  - 若 $j \gt 1$：在中间合并两个旧的连续段，$f_{i,j-1} \leftarrow f_{i,j-1}+(j-1) \times f_{i-1,j}$。

答案即为 $f_{n,1}$。时间复杂度 $\mathcal O(n^2)$。

```c++
const int N=2005,mod=1e9+7;
int n,s,t,f[N][N];
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
void solve(){
	cin>>n>>s>>t;
	f[0][0]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<i;j++){
			if(i==s||i==t){
				add(f[i][j+1],f[i-1][j]);
				if(j>0) add(f[i][j],f[i-1][j]);
			}
			else{
				add(f[i][j+1],1ll*(j+1-(i>s)-(i>t))*f[i-1][j]%mod);
				if(j>1) add(f[i][j-1],1ll*(j-1)*f[i-1][j]%mod);
			}
		}
	}
	cout<<f[n][1]<<endl;
}
```
