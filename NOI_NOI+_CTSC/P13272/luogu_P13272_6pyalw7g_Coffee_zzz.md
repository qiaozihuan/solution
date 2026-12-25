首先考虑第一问怎么做。

我们把对 $(i,j)$ 的操作看成一个从 $i$ 到 $j$ 的箭头，那么每次操作后，箭头处的 $a_j$ 会变成 $a_j-a_i$，箭尾处的 $a_i$ 会变为 $0$。由于对 $0$ 操作是没有意义的，所以每对 $(i,j)$ 最多被操作一次。

显然，对于形如 $l \rightarrow l+1 \rightarrow \cdots \rightarrow r-1 \rightarrow r$ 的箭头：

- 其操作顺序一定是从左往右的；
- 操作结束后 $a_l \sim a_{r-1}$ 的值均为 $0$；
- 操作结束后 $a_r$ 的值等于 $[l,r]$ 中所有与 $r$ 奇偶性相同的 $i$ 所对应的 $a_i$ 的和减去 $[l,r]$ 中所有与 $r$ 奇偶性不同的 $i$ 所对应的 $a_i$ 的和。

形如 $l \leftarrow l+1 \leftarrow \cdots \leftarrow r-1 \leftarrow r$ 的箭头同理。

对于最终序列，如果 $(i,i+1)$ 之间不存在箭头，我们就把它切开，这样切开后的每一段一定形如 $l \rightarrow l+1 \rightarrow \cdots \rightarrow k-1 \rightarrow k \leftarrow k+1 \leftarrow \cdots \leftarrow r-1 \leftarrow r$，其中：

- $a_l \sim a_{k-1}$ 和 $a_{k+1} \sim a_r$ 的值均为 $0$；
- $a_k$ 的值等于 $[l,r]$ 中所有与 $k$ 奇偶性相同的 $i$ 所对应的 $a_i$ 的和减去 $[l,r]$ 中所有与 $k$ 奇偶性不同的 $i$ 所对应的 $a_i$ 的和。

接下来考虑区间 $[l,r]$ 缩成的 $k$ 有什么限制。令 $val_{l,r}$ 等于 $[l,r]$ 中所有奇数位置的和减去所有偶数位置的和，那么：

- 若 $val_{l,r}\gt 0$，则 $k$ 需要为奇数；
- 若 $val_{l,r}\lt 0$，则 $k$ 需要为偶数；
- 若 $val_{l,r}=0$，则 $k$ 没有奇偶性的限制。

同时，操作过程中还不能出现负数。设以 $i$ 为左端点向右操作最多可以操作到 $pl_i$，以 $i$ 为右端点向左操作最多可以操作到 $pr_i$，则 $k$ 需要位于 $[pr_r,pl_l]$ 中。

于是可以设 $f_i$ 表示前 $i$ 个数的贡献的最大值，预处理一下 $mb_{l,r,0/1}$ 表示 $[l,r]$ 中偶数 / 奇数位置的 $b_i$ 的最小值，$sb_i$ 表示 $b_1 \sim b_i$ 的和；初始化 $f_0=0$，$f_i=-\inf$，转移时枚举这一段的左端点 $j\ (1 \le j \le i)$，转移方程为：

$$
f_i=
\begin{cases}
\max(f_i,f_{j-1}+sb_i-sb_{j-1}) & val_{j,i}=0\\
\max(f_i,f_{j-1}+sb_i-sb_{j-1}-mb_{j,i,1}) & val_{j,i}\gt0\\
\max(f_i,f_{j-1}+sb_i-sb_{j-1}-mb_{j,i,0}) & val_{j,i}\lt0
\end{cases}
$$

答案即为 $f_n$。

接着考虑第二问怎么做，即如何做到不重。

第一问的做法可能会出现的问题是：对于区间 $[l,r]$，它可以被拆成 $[l,m]$ 和 $[m+1,r]$，其中如果 $val_{l,m}=0$ 且 $[l,r]$ 缩成的 $k$ 在 $[m+1,r]$ 中，那么 $[l,r]$ 所形成的最终序列就会和 $[l,m]$ 与 $[m+1,r]$ 拼起来所形成的最终序列一致。这启示我们修改一下 $pl_i$ 和 $pr_i$ 的定义，使其操作到 $0$ 也停下，这样就可以做到不重了。

于是可以设 $g_i$ 表示前 $i$ 个数的贡献的和，预处理一下 $sic_{l,r,0/1}$ 表示 $[l,r]$ 中偶数 / 奇数位置的 ${c_i}^{-1}$ 的和，$pc_i$ 表示 $c_1\sim c_i$ 的乘积，$pic_i$ 表示 ${pc_i}^{-1}$；初始化 $g_0=1$，$g_i=0$，转移时枚举这一段的左端点 $j\ (1 \le j \le i)$，转移方程为：

$$
g_i=
\begin{cases}
g_i+g_{j-1}\times pc_i \times pic_{j-1} & val_{j,i}=0\\
g_i+g_{j-1}\times pc_i \times pic_{j-1} \times sic_{j,i,1} & val_{j,i}\gt 0\\
g_i+g_{j-1}\times pc_i \times pic_{j-1} \times sic_{j,i,0} & val_{j,i}\lt 0
\end{cases}
$$

答案即为 $g_n$。时间复杂度 $\mathcal O(n^2)$。

```c++
const int N=5005,inf=1e9,mod=1e9+7;
int n,a[N],b[N],c[N],ic[N],pc[N],pic[N],l[N],r[N],tmp[N],mb[N][N][2],sic[N][N][2],g[N];
ll d[N],sb[N],f[N];
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1) res=1ll*res*a%mod;
		b>>=1,a=1ll*a*a%mod;
	}
	return res;
}
void add(int &a,int b){
	a+=b;
	if(a>=mod) a-=mod;
}
void solve(){
	cin>>n,pc[0]=pic[0]=1;
	for(int i=1;i<=n;i++) cin>>a[i],d[i]=d[i-1]+(i&1?a[i]:-a[i]);
	for(int i=1;i<=n;i++) cin>>b[i],sb[i]=sb[i-1]+b[i];
	for(int i=1;i<=n;i++) cin>>c[i],ic[i]=ksm(c[i],mod-2),pc[i]=1ll*pc[i-1]*c[i]%mod,pic[i]=1ll*pic[i-1]*ic[i]%mod;
	for(int i=1;i<=n;i++){
		l[i]=r[i]=i;
		for(int j=1;j<=n;j++) tmp[j]=a[j];
		while(l[i]<n&&tmp[l[i]]&&tmp[l[i]]<=tmp[l[i]+1]) tmp[l[i]+1]-=tmp[l[i]],l[i]++;
		for(int j=1;j<=n;j++) tmp[j]=a[j];
		while(r[i]>1&&tmp[r[i]]&&tmp[r[i]]<=tmp[r[i]-1]) tmp[r[i]-1]-=tmp[r[i]],r[i]--;
	}
	for(int i=1;i<=n;i++){
		mb[i][i-1][0]=mb[i][i-1][1]=inf;
		sic[i][i-1][0]=sic[i][i-1][1]=0;
		for(int j=i;j<=n;j++){
			mb[i][j][0]=mb[i][j-1][0];
			mb[i][j][1]=mb[i][j-1][1];
			mb[i][j][j&1]=min(mb[i][j][j&1],b[j]);
			sic[i][j][0]=sic[i][j-1][0];
			sic[i][j][1]=sic[i][j-1][1];
			add(sic[i][j][j&1],ic[j]);
		}
	}
	f[0]=0,g[0]=1;
	for(int i=1;i<=n;i++){
		f[i]=-1ll*inf*inf,g[i]=0;
		for(int j=1;j<=i;j++){
			if(l[j]<r[i]) continue;
			ll val=d[i]-d[j-1];
			int sgn=val>0,x=max(j,r[i]),y=min(i,l[j]);
			if(val==0){
				f[i]=max(f[i],f[j-1]+sb[i]-sb[j-1]);
				add(g[i],1ll*g[j-1]*pc[i]%mod*pic[j-1]%mod);
			}
			else{
				f[i]=max(f[i],f[j-1]+sb[i]-sb[j-1]-mb[x][y][sgn]);
				add(g[i],1ll*g[j-1]*pc[i]%mod*pic[j-1]%mod*sic[x][y][sgn]%mod);
			}
		}
	}
	cout<<f[n]<<' '<<g[n]<<endl;
}
```
