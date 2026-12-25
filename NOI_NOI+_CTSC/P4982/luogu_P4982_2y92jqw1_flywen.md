鉴于我太菜了，看不懂出题人的题解，所以我直接随便一卡过去了。

注意到 $m\leq7$，容易想到状压；然后 $n\leq10^7$，容易想到矩阵快速幂。

我们考虑把一个周期的转移矩阵处理出来，然后快速幂，最后补上余数即可。

时间复杂度 $O(2^{3m}(k+\log\frac{n}{k}))$。

考虑卡常。

我们发现余数的转移可以和周期一起计算。

对于矩阵乘法，我们可以采取优化取模，如果位置是 $0$ 就跳过等措施。

~~此外，我的快读不如 scanf。~~

然后就过了。

```cpp line-numbers
#define N 128
#define ll long long
#define p 1000000007
int n,m,f,K;
int a[400];
struct mt{ll a[N][N];}ans,ful,cur;
mt mul(const mt x,const mt y){
	mt r;
	for(int i=1;i<(1<<m);++i){
		for(int j=1;j<(1<<m);++j)r.a[i][j]=0;
	}
	for(int i=1;i<(1<<m);++i){
		for(int k=1;k<(1<<m);++k){
			if(!x.a[i][k])continue;
			for(int j=1;j<(1<<m);++j){
				if(!y.a[k][j])continue;
				r.a[i][j]+=x.a[i][k]*y.a[k][j];
				if(r.a[i][j]>p)r.a[i][j]%=p;
			}
		}
	}
	return r;
}
mt qpow(mt x,int k){
	mt r;
	for(int i=1;i<(1<<m);++i){
		for(int j=1;j<(1<<m);++j)r.a[i][j]=0;
		r.a[i][i]=1;
	}
	while(k){
		if(k&1)r=mul(r,x);
		x=mul(x,x);k>>=1;
	}
	return r;
}
int main(){
	scanf("%d%d%d",&n,&m,&K);
	for(int i=1;i<=K;++i){
		int c;scanf("%d",&c);
		for(int j=1;j<=c;++j){
			int x;scanf("%d",&x);
			a[i]|=(1<<(x-1));
		}
	}
	n--;
	for(int i=1;i<(1<<m);++i)ans.a[i][i]=ful.a[i][i]=1;
	for(int i=1;i<=K;++i){
		int nxt=i==K?1:i+1;
		for(int j=0;j<(1<<m);++j){
			if((a[i]|j)!=a[i])for(int k=1;k<(1<<m);++k)cur.a[j][k]=0;			
			else for(int k=1;k<(1<<m);++k)cur.a[j][k]=(a[nxt]|k)==a[nxt]&&((j&k)==0);
		}
		if(i<=n%K)ans=mul(ans,cur);
		else ful=mul(f?ful:ans,cur),f=1;
	}
	if(n/K)ans=mul(qpow(f?ful:ans,n/K),ans);
	ll r=0;
	for(int i=1;i<(1<<m);++i){
		for(int j=1;j<(1<<m);++j)r=(r+ans.a[i][j])%p;
	}
	printf("%lld",r);
	return 0;
}
```
