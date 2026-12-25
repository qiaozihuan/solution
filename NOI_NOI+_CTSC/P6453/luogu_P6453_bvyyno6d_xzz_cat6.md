看到大家都用的二叉树，写一下不用二叉树的题解，我主要结合代码讲解。

### 题解
首先，这张看着就不怎么友好的图，我们需要对他进行一些处理，跟大部分题解一样，我们可以将这张图按行分成若干个矩阵，每个矩阵最多跟下面的一个矩阵相连，如图，这是我自己造的一组数据：

![](https://cdn.luogu.com.cn/upload/image_hosting/boa9qjzu.png)

我们会发现，除了最下面的矩阵，其他矩阵的下面，仅会有一个矩阵与其相连，如浅蓝色在下面只和黄色相连，这是显然的。因此，以最下面的矩阵为根（红色矩阵），整张图构成了一个树形结构。

```cpp
int build(int l,int r){
	int u=l;
	for(rint i=l;i<=r;i++){//找区间最小值 
		if(h[i]<h[u])	u=i;
	}
	int id=++tot;//给这个矩阵编号 
	a[id]=h[u],b[id]=r-l+1;//矩阵长宽 
	for(rint i=l;i<=r;i++)	h[i]-=a[id]; //所有这个区间的的高度减去矩阵的长 
	int lst=0;
	for(rint i=l;i<=r;i++){//找所有非0连续区间，递归建树 
		if(!h[i]){
			if(lst)	e[id].push_back(build(lst,i-1)); 
			lst=0;
		}
		else{
			if(!lst)	lst=i;
		}
	}
	if(lst)	e[id].push_back(build(lst,r));//不要忘记最后的区间 
	return id;
}
```

我们给每一个矩阵编号，进行树形 DP，设一个矩阵长宽分别为 $a_i$，$b_i$，dp 状态为 $f_{i,j}$，表示以第 $i$ 个节点为根的子树中填 $j$ 个格子的方案数，接下来是一个类似背包的过程，讲解放代码里。

```cpp
void dfs(int u){
	f[u][0]=1;//赋初值 
	for(auto v:e[u]){//处理u儿子的矩阵 
		dfs(v);
		for(rint i=m;i>=1;i--){//模拟背包，注意倒序 
			for(rint j=1;j<=i;j++){//j从1开始 
				f[u][i]+=f[u][i-j]*f[v][j]%mod;  
				f[u][i]%=mod;
			}//注意取模 
		}
	}
	for(rint i=m;i>=1;i--){//处理u本身的矩阵 
		for(rint j=0;j<i;j++){//枚举i、j，i、j不做解释了 
			f[u][i]+=f[u][j]*A(a[u],i-j)%mod*C(b[u]-j,i-j)%mod;//选出i-j个行，i-j个列，去除已选过的列 
			f[u][i]%=mod;
		}
	}
}
```

答案输出 $f_{rt,m}$。

最后想说一下我的逆元处理，时间复杂度为线性，有兴趣可以看一下[这里](https://www.cnblogs.com/NicoDafaGood/p/7569476.html)，有问题可以回复[这里](https://www.luogu.com.cn/discuss/809012)。


完整无注释代码：
```cpp
#include<bits/stdc++.h>
#define int long long
#define mod 1000000007
#define maxn 510
#define maxm 1000010
#define rint register int
using namespace std;

int n,m,h[maxn];
int inv[maxm],fact[maxm],pmod[maxm];
int qpow(int a,int b){
	if(!b)	return 1;
	int k=qpow(a,b/2);
	if(b&1)	return k*k%mod*a%mod;
	return k*k%mod;
}
bool vis[maxm];
void pri(){
	pmod[1]=1;
	for(int i=2;i<maxm;i++){
		if(!vis[i]){
			pmod[i]=qpow(i,mod-2);
		}
		for(int j=2;j*i<maxm;j++){
			vis[j*i]=1;
			pmod[j*i]=pmod[i]*pmod[j]%mod;
			if(!(j%i))	break;
		}
	}
}
void init(){
	pri();
	fact[0]=inv[0]=1;
	for(rint i=1;i<maxm;i++){
		fact[i]=fact[i-1]*i%mod;
		inv[i]=inv[i-1]*pmod[i]%mod;
	}
}
int C(int x,int y){
	if(y>x||y<0||x<0)	return 0;
	return 	fact[x]*inv[y]%mod*inv[x-y]%mod;
}
int A(int x,int y){
	if(y>x||y<0||x<0)	return 0;
	return fact[x]*inv[x-y]%mod;
}

int tot;
int a[maxn],b[maxn],rt;
vector<int> e[maxn];
int build(int l,int r){
	int u=l;
	for(rint i=l;i<=r;i++){
		if(h[i]<h[u])	u=i;
	}
	int id=++tot;
	a[id]=h[u],b[id]=r-l+1;
	for(rint i=l;i<=r;i++)	h[i]-=a[id];
	int lst=0;
	for(rint i=l;i<=r;i++){
		if(!h[i]){
			if(lst)	e[id].push_back(build(lst,i-1));
			lst=0;
		}
		else{
			if(!lst)	lst=i;
		}
	}
	if(lst)	e[id].push_back(build(lst,r));
	return id;
}
int f[maxn][maxn];
void dfs(int u){
	f[u][0]=1;
	for(auto v:e[u]){
		dfs(v);
		for(rint i=m;i>=1;i--){
			for(rint j=1;j<=i;j++){
				f[u][i]+=f[u][i-j]*f[v][j]%mod;
				f[u][i]%=mod;
			}
		}
	}
	for(rint i=m;i>=1;i--){
		for(rint j=0;j<i;j++){
			f[u][i]+=f[u][j]*A(a[u],i-j)%mod*C(b[u]-j,i-j)%mod;
			f[u][i]%=mod;
		}
	}
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n>>m;
	init();
	for(rint i=1;i<=n;i++){
		cin>>h[i];
	}
	rt=build(1,n);
	dfs(rt);
	cout<<f[rt][m]<<endl;
	return 0;
} 
```
