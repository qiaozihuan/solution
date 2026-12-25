# [P6669](https://www.luogu.com.cn/problem/P6669)

思路：看到组合数并且模数较小一般考虑卢卡斯定理，题目可以改写成 $\sum_{i=0}^{n} \sum _{j=0}^{\min(i,m)} \binom{i}{j}\equiv 0(\bmod k)$。把这个组合数拆成 $k$ 进制下每一位，如果组合数为 $0$ 那么中间一定出现过 $n<m$ 的情况，于是这道题就变成了构造一个 $i,j$ 使得存在 $i$ 在 $k$ 进制下某一位小于 $j$。这是简单的，直接进行数位 dp 即可。

### code

```cpp
int k;
ll n,m;
int f[65][2][2][2][2];
int a[65],b[65];
int len;
inline int dp(int pos,bool ok,bool flag_x,bool flag_n,bool flag_m){
	if(!pos) return ok;
	int &res= f[pos][ok][flag_x][flag_n][flag_m];
	if(res!=-1) return res;
	res=0;
	int maxx_n=(flag_n==0)?a[pos]:k-1;
	int maxx_m=(flag_m==0)?b[pos]:k-1;
	for(int i=0;i<=maxx_n;++i){
		for(int j=0;j<=(flag_x?maxx_m:min(i,maxx_m));++j){
			//cout<<pos<<' '<<i<<' '<<j<<' '<<dp(pos-1,ok|(i<j),flag_x|(j<i),flag_n|(i<maxx_n),flag_m|(i<maxx_m))<<endl;
			res=(res+dp(pos-1,ok|(i<j),flag_x|(j<i),flag_n|(i<maxx_n),flag_m|(j<maxx_m)))%mod;
		}
	}
	//cout<<pos<<' '<<res<<endl;
	return res;
}
inline void solve(){
	read(n,m);
	fill0(a),fill0(b);
	fill1(f);
	len=0;
	for(int i=1;n;++i,n/=k) a[i]=n%k,len=max(len,i);
	for(int i=1;m;++i,m/=k) b[i]=m%k,len=max(len,i);
	write(dp(len,0,0,0,0));
	putchar('\n');
}
```
