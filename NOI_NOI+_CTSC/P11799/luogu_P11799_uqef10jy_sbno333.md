原式不好处理，考虑最一点变化。

$$\sum_{i=1}^n \sum_{j=1}^n \sum_{k=0}^m \min(a_i \oplus k, a_j \oplus k)=2\sum_{i=1}^n \sum_{j=i+1}^n \sum_{k=0}^m \min(a_i \oplus k, a_j \oplus k)+\sum_{i=1}^n\sum_{j=0}^m (a_i\oplus j)$$

我们先看后面的式子，我们避不开计算它，我们不妨设 $f(n,m)=\sum_{i=0}^m (n\oplus i)$。

只能拆位！

对于每一位分别考虑，这一位为 $1$ 的数量要考虑 $0\sim m$ 中 $0$ 的数量和 $1$ 的数量，看 $n$ 这一位是 $0$ 还是 $1$，然后选一个计算答案，这并不困难。

后面的可以完成了，问题是前面的。

由于最小值的存在，先排序。

然后我们考虑 $O(n^2\log V)$ 的算法，即我们要解决 $g(x,y,m)=\sum_{i=0}^m \min(x\oplus i,y\oplus i)$。

拆位！

考虑对于每一位，二者可能相同，可能不同。

相同不影响选择哪一个。

不相同才是重点！

二者怎么异或同一个值这个不同和相同都不变。

考虑对于不相同的最高位，显然二者存在 $0$，哪个这一位是 $0$ 就选择哪个。

于是这一位就惨了，永远为 $0$。

具体选择哪一个其实由二者异或的数这一位的值决定。

容易看出会分很多段，仍然不好处理。

我们再仔细考虑，二者异或的值从 $0$ 到 $m$ 增加时，这一位发生变化，此时 $\min(x\oplus i,y\oplus i)$ 这一位不变，相同位不需要考虑选择哪个，不同位此时其实也不改变，对象变了，但是 $i$ 这些位也变了，相当于没变，我们可以当做对象没变，接下来相当于低位变小，知道临近最高不同位在此临近改变，我们可以将这一段翻转一下，和对象不变，一直增加没区别，之后又一次变成自己变化。

但是最后一段走不完，而且是对象变化阶段，还是需要当做对象变化，这样就分成了两段，每一段调用 $f$ 函数就可以让复杂度只有 $O(\log V)$ 了。

我们可以额定小的那个为自己，方便处理。

然后我们继续尝试改良算法，我们两段分别考虑，先考虑第一段，我们从大到小枚举，我们对于一个数，额定它为自己，然后枚举每一位表示最高不同位，维护前面有多少满足条件（如果用哈希表，常数巨大，略找性质可知这是一段连续区间，降低常数），然后第一段只和自己有关，直接乘就行了。

然后第二段，从小到大枚举，枚举的是对象，与上面同理，不再赘述。

这个算法常数巨大~~虽然不知道为什么~~，卡了两个半小时才过。

时间复杂度 $O(n\log^2 V)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define mod 998244353ll
inline int read() {
  int x = 0, w = 1;
  char ch = 0;
  while (ch < '0' || ch > '9') { 
    if (ch == '-') w = -1;       
    ch = getchar();               
  }
  while (ch >= '0' && ch <= '9') { 
    x = x * 10 + (ch - '0'); 
    ch = getchar();
  }
  return x * w;
}
int a[200009];
int N;
int dp[200009][39];
int n,m;
inline int dd(int n,int m,int i){
	if(i==114514ll){
		return 0ll;
	}
	if(n&(1ll<<i)){
		return (m+1-((m+1)/(1ll<<(i+1))*(1ll<<i)+max((m+1)%(1ll<<(i+1))-(1ll<<i),0ll)))*(1ll<<i);
	}
	return ((m+1)/(1ll<<(i+1))*(1ll<<i)+max((m+1)%(1ll<<(i+1))-(1ll<<i),0ll))*(1ll<<i);
}
inline int c(int n,int mm,int x){
	int zz;
	if(mm!=31ll)
	zz=((m>>(mm+1))<<(mm+1))+(1ll<<mm)-1;
	else
	zz=m;
	return (dp[n][mm]-dd(a[n],zz,x))%mod;
}
int ans;
int mp[39];
inline void _main(){
	for(int i=n;i>=1;i--){
		for(int j=0;j<=N+1;j++){
			if((a[mp[j]]>>j)!=(a[i]>>j)||!mp[j]){
				mp[j]=i;
			}
		}
		for(int j=0;j<=N;j++){
			if(a[i]&(1ll<<j)){
				continue;
			}
			int gs;
			gs=(mp[j+1]-i)-(mp[j]-i);
			gs%=mod;
			if(m&(1ll<<j)){
				ans+=gs*c(i,j,j);
			}else{
				ans+=gs*c(i,31ll,j);
			}
			ans%=mod;
		}
		ans+=(mp[0]-i)*c(i,31ll,114514ll);
		ans%=mod;
		
	}
	for(int j=0;j<=N+1;j++){
		mp[j]=0;
	}
	for(int i=1;i<=n;i++){
		for(int j=0;j<=N+1;j++){
			if((a[mp[j]]>>j)!=(a[i]>>j)||!mp[j]){
				mp[j]=i;
			}
		}
		for(int j=0;j<=N;j++){
			if((a[i]&(1ll<<j))==0){
				continue;
			}
			int gs;
			gs=(i-mp[j+1])-(i-mp[j]);
			gs%=mod;
			if(m&(1ll<<j)){
				ans+=((c(i,31ll,j)-c(i,j,j)+mod))%mod*gs%mod;
				ans%=mod;
			}
		}
	}
}
signed main(){
	std::ios::sync_with_stdio(0);
	cin.tie(0);
	n=read(),m=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	sort(a+1,a+1+n);
	N=30;
	for(int i=1;i<=n;i++){
		for(int j=0ll;j<=30ll;j++){
			int mm;
			mm=((m>>(j+1ll))<<(j+1ll))+(1ll<<j)-1ll;
			for(int c=0ll;c<=30ll;c++){
				dp[i][j]+=dd(a[i],mm,c);
			}
		}
		for(int c=0;c<=30;c++){
			dp[i][31]+=dd(a[i],m,c);
		}
	}
	_main();
	ans*=2;
	ans%=mod;
	for(int i=1;i<=n;i++){
		ans+=c(i,31ll,114514ll);
		ans%=mod;
	}
	cout<<ans;
	return 0;
}
```
