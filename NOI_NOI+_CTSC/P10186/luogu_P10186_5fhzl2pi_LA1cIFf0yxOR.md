#手把手教你如何获得最优解倒数第三#

首先显然对于一条符合题意的直线，其一定经过一个点 $(x,y)$ 满足 $\gcd(x,y)=1$。

于是式子可以写成 $\sum\limits_{x}\sum\limits_{y}[\gcd(x,y)=1]\min^2(\lfloor\dfrac nx\rfloor,\lfloor\dfrac ny\rfloor)$。

$\min$ 不太好处理，所以考虑枚举。容易发现 $\min$ 相同的一些 $(x,y)$ 形状相当于是一个大正方形减去一个小正方形，另外由于 $x$ 和 $y$ 是对称的所以可以直接一次整除分块解决。

现在问题变成了求 $\sum\limits_{x=1}^k\sum\limits_{y=1}^k[\gcd(x,y)=1]$。这个很容易：

$$
\begin{array}{cl}
&
\sum\limits_{x=1}^k\sum\limits_{y=1}^k[\gcd(x,y)=1]\\
=&\sum\limits_{x=1}^k\sum\limits_{y=1}^k\sum\limits_{d|x,d|y}\mu(d)\\
=&\sum\limits_{d=1}^k\mu(d)\lfloor\dfrac kd\rfloor^2
\end{array}
$$

直接整除分块+杜教筛即可。

复杂度还是 $O(n^{\frac 23})$ 但是常数较大，通过以下卡常就能解决：

1. 加减运算尽量减少取模而改为直接判断
2. 在两层整除分块中会要用到上一次的值，直接存下来不要重新算
3. 前面线性筛预处理大概 $3\times 10^6$ 跑的最快
4. 整除分块的时候避免 `l=r+1` 溢出使用 `unsigned int` 而非 `long long`，这个能快一倍

```cpp
bool isnp[3000005];
int mu[3000005];
vector<int>pr;
void sieve(int n){// 线性筛 mu
	mu[1]=1;
	for(int i=2;i<=n;i++){
		if(!isnp[i])pr.push_back(i),mu[i]=mod-1;
		for(auto j:pr){
			if(i*j>n)break;
			isnp[i*j]=1;
			mu[i*j]=sub(0,mu[i]);
			if(i%j==0){
				mu[i*j]=0;
				break;
			}
		}
	}
	for(int i=1;i<=n;i++)Add(mu[i],mu[i-1]);
}
unordered_map<int,int>mp;
int Smu(int n){// 杜教筛算前缀和
	if(n<=3000000)return mu[n];
	if(mp.count(n))return mp[n];
	int ans=1;
	for(unsigned int l=2,r;l<=n;l=r+1)r=n/(n/l),Sub(ans,mul(Smu(n/l),(r-l+1)%mod));
	return mp[n]=ans;
}
int f(int n){// 内层整除分块
	int ans=0;
	for(unsigned int l=1,r,lst=0,tmp;l<=n;l=r+1,lst=tmp){
		r=n/(n/l);
		Add(ans,mul(sub(tmp=Smu(r),lst),mul((n/l)%mod,(n/l)%mod)));
	}
	return ans;
}

void __INIT__(){ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);}
void __SOLVE__(int _cs){
	sieve(3000000);
	int n;
	cin>>n;
	int ans=0,lst=0;// 外层整除分块
	for(unsigned int l=1,r;l<=n;l=r+1){
		r=n/(n/l);
		int tmp=(mod-lst)%mod;
		Add(tmp,lst=f(r));
		Add(ans,mul(tmp,qpow(n/l,2)));
	}
	cout<<ans<<"\n";
}
```
