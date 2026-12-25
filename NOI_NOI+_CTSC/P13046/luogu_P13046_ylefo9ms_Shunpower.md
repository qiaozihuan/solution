简单题，但是不知道为啥我一直想得一团糟然后写了一堆垃圾出来。

--------

考虑 dp 这个划分，$f_{i,0/1}$ 表示以 $i$ 结尾的划分，最后一段是否能被整除。

考虑我们从 $j$ 进行转移，需要判定 $(j,i]$ 是否是能被 $D$ 整除的。显然这等价于，设 $h_i$ 表示前缀为 $i$ 构成的十进制数，那么 $h_i\equiv h_j\cdot 10^{i-j}\pmod D$。

移项，$h_i\cdot 10^{-i}\equiv h_j\cdot 10^{-j}\pmod D$。注意到 $D$ 只有 $10^6$ 级别，所以我们把这个算出来然后前缀和优化就做完了！吗？

然而 $10$ 不一定有逆元。我们可以把 $D$ 中的 $2,5$ 因子给拆出来，得到一个 $P=2^i5^j$，剩下的则变成 $Q=\frac{D}{P}$。由于 $P\perp Q$，那么两个数关于 $D$ 同余实际上等价于关于 $P$ 同余又关于 $Q$ 同余。

回到我们最初的判定条件，实际上我们需要判定 $(j,i]$ 构成的数是否既被 $P$ 整除又被 $Q$ 整除。$Q$ 的部分因为 $Q\perp 10$，所以可以用上面那个需要逆元的条件来判定；而 $P$ 的部分可以发现，由于 $P\le D$，因此所有在最小的 $\log D$ 位以前的数位因为至少贡献一个 $10^{\log D}$ 所以一定被 $P$ 整除，于是判定是否被 $P$ 整除等价于判定最后 $\log D$ 位是否被 $P$ 整除。

于是转移时暴力转移 $\log D$ 位，再往前用前缀和优化，时间复杂度 $\mathcal O(n\log D)$。

```cpp
const int mod=1e9+7;
int tc;
string s;
int n;
int D,oD;
int dp[N][2];
int hsh[N];
int pow10[N];
int pow10P[N];
int inv10;
int bol[N*10][2];
int allsum;
il void add(int &x,int y){
	x+=y;
	if(x>=mod) x-=mod;
}
void exgcd(int &x,int &y,int a,int b){
	if(!b){
		y=0;
		x=1;
		return;
	}
	exgcd(y,x,b,a%b);
	y-=a/b*x;
}
int solve(){
	memset(bol,0,sizeof bol);
	allsum=0;
	cin>>s>>D;
	oD=D;
	s='@'+s;
	n=s.length()-1;
	pow10[0]=1%oD;
	fr1(i,1,n) pow10[i]=10*pow10[i-1]%oD;
	int P=1;
	while(D%2==0) D/=2,P=P*2;
	while(D%5==0) D/=5,P=P*5;
	pow10P[0]=1%P;
	fr1(i,1,n) pow10P[i]=10*pow10P[i-1]%P;
	int tmp;
	exgcd(inv10,tmp,10,D);
	inv10=(inv10%D+D)%D;
	fr1(i,1,n){
		hsh[i]=(hsh[i-1]*10+(s[i]-'0'))%D;
	}
	int powiv=1;
	fr1(i,1,n){
		powiv=1ll*powiv*inv10%D;
		hsh[i]=1ll*hsh[i]*powiv%D;
	}
	fr1(i,1,n) dp[i][0]=dp[i][1]=0;
	dp[0][1]=1;
	fr1(i,1,n){
		int sum=(s[i]-'0')%oD;
		int sumP=(s[i]-'0')%P;
		fr2(j,i-1,max(i-20,0)){
			if(sum==0){
				add(dp[i][1],dp[j][1]);
				add(dp[i][1],dp[j][0]);
			}
			else add(dp[i][0],dp[j][1]);
			(sum+=pow10[i-j]*(s[j]-'0')%oD)%=oD;
			(sumP+=pow10P[i-j]*(s[j]-'0')%P)%=P;
		}
		if(i-21>=0){
			add(bol[hsh[i-21]][0],dp[i-21][0]);
			add(bol[hsh[i-21]][1],dp[i-21][1]);
			add(allsum,dp[i-21][1]);
		}
		if(sumP==0){
			add(dp[i][1],bol[hsh[i]][0]);
			add(dp[i][1],bol[hsh[i]][1]);
			add(dp[i][0],(allsum+mod-bol[hsh[i]][1])%mod);
		}
		else{
			add(dp[i][0],allsum);
		}
	}
	return (dp[n][0]+dp[n][1])%mod;
}
int main(){
#ifdef Shun
	freopen(".in","r",stdin);
	freopen(".out","w",stdout);
#endif
	ios::sync_with_stdio(false);
	cin>>tc;
	fr1(i,1,tc) cout<<"Case #"<<i<<": "<<solve()<<'\n';
	ET;
}
//ALL FOR Zhang Junhao.
```
