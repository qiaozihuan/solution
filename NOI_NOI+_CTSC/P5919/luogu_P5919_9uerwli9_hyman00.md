## P5919 题解

首先注意到一个排列 $p$ 的 `order` 等于它的所有环长的 $\operatorname{lcm}$，因为每进行一次置换相当于每个环 `rotate` 一个位置，于是问题转化为求出 $\sum c_i=n$ 使得 $\operatorname{lcm}(c_1,\dots,c_k)$ 最大。

然后考虑这样的问题：要求 `order` 恰好等于 $x$ ，排列最小长度。

假设我们有一组解 $c_1,\dots,c_k$，可以使用调整法得到最优解：

- $c_i=1$，直接删去这个数，这说明不能有 $1$；
- $c_i=\prod_{i=1}^{m}p_i^{k_i},m>1$，可以将它分为所有的 $p_i^{k_i}$，这说明一个数不能有多个不同质因子；
- $c_i=p^{k_1},c_j=p^{k_2},i\ne j,k_1\le k_2$，删去 $c_i$，这说明同一个质因子的幂只会出现一次。

于是设 $x=\prod_{i=1}^{m}p_i^{k_i}$，则最优解为 $\sum p_i^{k_i}$。

由于互质，问题转化为求出 $\sum c_i=n,\gcd(c_1,\dots,c_k)=1$ 使得 $\prod c_i$ 最大。

然后就可以 `dp` 了，考虑 `dp[i][j]` 表示用了前 `i` 个素数，长度上限为 `j` ，最大的答案。

转移枚举当前素数不加入或者加入几次方的，乘起来就行，要记录路径。

这个答案可能很大，但是发现 `dp` 的操作只涉及乘法以及 `max` ，可以对所有数取 `log` 计算，由于本题限制特殊不容易卡精度，`double` 就够用了。

还原路径时还要注意总长度不够要补 1。

最后一个问题就是，知道了所有 $c_i$，怎么构造字典序最小。

考虑从前往后依次填数，最前面肯定贪心填 $2,3,\dots,x,1$ 作为第一个环，然后 $x+2,x+3,\dots,x+y,x+1$ 作为第二个环……

因此把 $c$ 数组从小到大排序然后填进去即可。

复杂度预处理 $O(n\pi(n))$，询问 $O(n)$。

代码

```c++
#define db double
const int N=10004,M=200;
int n;
int isp[N],pr[N],cp;
db cln[N];
vi prp[N];
pair<db,int>dp[M][N];
void pre(){
	rept(i,2,N){
		if(!isp[i]){
			pr[cp]=i;
			prp[cp]=vi(1,0);
			for(int j=i;j<N;j*=i)prp[cp].pb(j);
			cln[cp++]=log(i);
		}
		rep(j,cp){
			if(i*pr[j]>=N)break;
			isp[i*pr[j]]=1;
			if(i%pr[j]==0)break;
		}
	}
	rep(i,M)rep(j,N)dp[i][j]={.0,0};
	rep(i,M-1){
		db cc=cln[i];
		rep(j,N){
			rep(k,sz(prp[i])){
				if(j+prp[i][k]>=N)break;
				Mx(dp[i+1][j+prp[i][k]],{dp[i][j].F+cc*k,prp[i][k]});
			}
		}
	}
}
void run(){
	int n;
	cin>>n;
	int cx=M-1,cy=n;
	vi ans;
	while(cx){
		int k=dp[cx][cy].S;
		if(k)ans.pb(k);
		cx--;cy-=k;
	}
	rep(_,cy)ans.pb(1);
	sort(all(ans));
	int cc=1;
	for(int i:ans){
		rept(j,cc+1,cc+i)cout<<j<<" ";
		cout<<cc<<" ";
		cc+=i;
	}
	cout<<"\n";
}
```
