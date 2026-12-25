### 题意

$n\leq 500$ 个物品的多重背包，背包容量为 $10^5$，求填满背包至无法放下任何物品的方案数。

### 题解

考虑朴素的多重背包计数怎么做，暴力枚举数量显然是 $O(n^2m)$ 的，而且不能用二进制分组优化。

但是类似于单调队列优化，我们把背包已用的体积按物品体积 $k_i$ 分组，具体的，对于 $k_i$ 模数相同的可以归在一起，且组间不会相互贡献，用前缀和优化即可跑到单次 $O(m)$ 插入新物品。

于是多重背包计数就做完了。

现在考虑题目中的限制。

首先容易想到的是，先把物品按照体积排序，枚举剩余没选的物品的最小值。

则，小于这个最小值的物品都要选出来，这些物品体积确定，个数确定，可以看作一个物品。

然后考虑大于这个最小值的物品，这些物品显然是任意选的，直接合并进来，这相当于是对这些物品跑一个后缀多重背包。

再考虑等于这个最小值的物品，我们要留一个最小值，保证最小值为我们枚举的数，相当于在所有体积为当前枚举的最小值的物品中删去一个，然后把余下的加入。

时间复杂度 $O(nm)$，不卡常。

### Code

```cpp
const int mod=19260817;
const int N=510;
const int M=1e5+10;
int n,a[N],c[N],m,ans;
void chk(int &x,int y){
	x=(x+y)%mod;
}

int g[M];
void calc(int i,int (&dp)[M]){
	memcpy(g,dp,sizeof g);//滚动数组
	for(int k=c[i];k<=m;k++){
		chk(g[k],g[k-c[i]]);//做前缀和
	}
	memset(dp,0,sizeof dp);

	for(int j=0;j<c[i];j++){
		for(int k=j;k<=m;k+=c[i]){
			if(k<c[i]) dp[k]=g[k];
			else if(k-c[i]*a[i]<c[i]) chk(dp[k],g[k]);
			else chk(dp[k],g[k]-g[k-c[i]*(a[i]+1)]);
		}
	}
}
int f[M],dp[M],sum[N];
signed main(){
	n=read();m=read();
	for(int i=1;i<=n;i++){
		a[i]=read();c[i]=read();
	}

	for(int i=1;i<=n;i++){
		for(int j=i;j<=n;j++){
			if(c[i]>c[j]) swap(c[i],c[j]),swap(a[i],a[j]);
		}
		sum[i]=sum[i-1]+c[i]*a[i];
	}//选择排序，当然你可以用 sort

	dp[0]=1;
	for(int i=n;i>=1;i--){
		memset(f,0,sizeof f);
		if(sum[i-1]<=m){
			for(int j=m;j>=sum[i-1];j--){
				chk(f[j],dp[j-sum[i-1]]);//相当于把前面的物品看成一个物品，插入到后缀背包中
			}

			a[i]--;calc(i,f);a[i]++;//删去一个，保证最小值，然后插入
			for(int j=m-c[i]+1;j<=m;j++) chk(ans,f[j]);
		}
		calc(i,dp);//后缀背包
	}
	if(sum[n]<m) ans=1;//特判掉背包装不满的情况
	cout<<(ans+mod)%mod;
	return 0;
}

```
