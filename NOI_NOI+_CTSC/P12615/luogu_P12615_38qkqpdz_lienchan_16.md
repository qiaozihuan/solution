## 思路 + 解法

注意到，累计攻击伤害达到 $k$ 时，击杀当前攻击位置之后的下一只怪兽，使其本回合无法攻击，一定是最优的。

直接逐回合模拟会因为攻击溢出和环形结构变得很麻烦。考虑把攻击过程按周期批量处理，易得 $k$ 个回合时不会有伤害溢出，假定其为一个周期。

### 1. 预处理一个周期内的击杀位置

先预处理一个长度为 $n$ 的周期中，每个位置会被击杀多少次，记为 $s_i$。因为当此位置之后没有怪兽时，击杀会在下一次循环进行，答案需加上这些数，因此记录很有必要。易得此答案不因周期影响，可累加。

### 2. 批量处理完整周期

设所有怪兽总血量为 $p$，令周期数为 $n$，$a_i$ 为第 $i$ 回合杀掉的怪兽前缀和。

答案即为 $\frac{(2p-h\times (n-1))\times n}{2}\times k-a_k\times n$。

注意加上 $s_i$ 的答案，并恢复剩余的 $m_i$。

### 3. 处理剩余周期

完整周期处理完后，还可能剩下 $p \bmod n$ 个未成整批的周期。重新计算这一小段的击杀位置，暴力模拟即可。注意要用辅助数组 $a_i$ 修正“杀的怪兽超过 $M$”的溢出部分。


预处理与模拟均为线性级别，故复杂度为 $O(n+k)$。

代码变量乱起的，可能会导致观感不适道歉。

## 参考代码

```cpp
#include<bits/stdc++.h>
#define INF 999999999
#define N 5010
#define ll long long
#define ld long double
#define il inline
#define space putchar(' ')
#define _for(i,u,v) for(int i=(u);i<=(v);i++)
#define for_(i,u,v) for(int i=(u);i>=(v);i--)
#define me(u,v) memset(u,v,sizeof(u))
using namespace std;
il ll read(){	ll x=0,f=1;	char ch=getchar/*_unlocked*/();	while(!isdigit(ch)){ if(ch == '-') f=-1; ch=getchar/*_unlocked*/();	}	while(isdigit(ch)){	x=(x << 1)+(x << 3)+(ch ^ 48);	ch=getchar/*_unlocked*/(); }	return x*f; }
il void write(ll x){	if(x<0) putchar('-'),x=-x;	if (x>9) write(x/10);	putchar(x%10+'0'); }
ll a[N],ano[N],s[N],minn[N];
int main(){
	//ios::sync_with_stdio(0);
	int n=read(),k=read(),p=0;
	_for(i,1,n){
		a[i]=read();
		p+=a[i];
	}  ll all=0; 
	_for(i,1,n){
		all=(all+k-1)%n+1;
		s[all]++;
	} all=0; 
	_for(i,1,k){
		all+=n;
		ano[i]=all/k+ano[i-1];
		all%=k;
	} _for(i,1,k) ano[i]+=ano[i-1];
	ll goes=p/n;
	_for(i,1,n) s[i]*=goes;
	ll ans=0;
	for_(i,n,1){
		if(a[i]<=s[i]){
			ans+=s[i]-a[i]; 
			a[i]=0;
		}else a[i]-=s[i],a[i-1]+=a[i];
	}  minn[0]=1e9+1;
	_for(i,1,n) minn[i]=min(minn[i-1],a[i]); 
	ll sum=0; 
	for_(i,n,1){
		if(a[i]>0){
			a[i]=max(0ll,min(a[i],minn[i])-sum);
			sum+=a[i]; 
		}
	} ans+=(p*2-n*(goes-1))*goes/2*k-ano[k]*goes;
	ll fin=p%n;
if(fin>0){
	ll war=fin*k/n+bool(fin*k%n);
	me(s,0); all=0;
	_for(i,1,fin){
		all=(all+k-1)%n+1;
		s[all]++;
	} for_(i,n,1){
		if(a[i]<=s[i]){
			ans+=s[i]-a[i]; 
			a[i]=0;
		}else a[i]-=s[i],a[i-1]+=a[i];
	} ans+=fin*war-ano[war];
	if(ano[war]-ano[war-1]>fin) ans+=ano[war]-ano[war-1]-fin;
} write(ans);
 return 0;
}
```
