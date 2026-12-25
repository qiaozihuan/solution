前置知识：[数位 dp](https://www.bilibili.com/video/BV1xM4y1J769)。

方法一是打表注意力集中硬瞪出规律。

```cpp
ll f(int x){
	ll ans=1;
	while(x){
		ans*=(x%10);
		x/=10;
	}
	if(ans<=9){
		return ans;
	}
	else{
		return f(ans);
	}
}
```
方法二是推导加感性理解。

为什么都是 $2^a3^b5^c7^d$，因为数位由 $0 \rightarrow 9$ 组成。

| 非 $0$ 数字 | 质因数分解  |
|:-:|:-:|
| $1$  | 无质因数  |
| $2$  | $ 2$ |
|  $3 $| $ 3$ |
| $4 $ | $ 2\times 2$ |
| $5$  |$ 5 $ |
| $6$  |  $2 \times 3$ |
|  $7$ | $7 $ |
| $ 8$ | $2\times 2\times 2$  |
| $9 $ | $3\times 3$  |

最后的 $f(x)$ 等于所有数位相乘，包含的质因数自然只有 $2,3,5,7$。因此可以表示为 $2^a3^b5^c7^d$。

$f(x)\rightarrow x$，我们从最终结果 $0\rightarrow  9$ 一直往外连（不超过范围即可），构成一棵树。最后能到达的所有点的集合，就是这个数字可以对应的答案。那么 $ans$ 就是该集合大小。也就是这个点的子树大小。

此时注意到质因数只有 $2,3,5,7$ 中的数字，且不超过 $\operatorname{max}n=10^{18}$ 的数字只有约 $66000$ 个。

我用的枚举方式可能有偏差。但是用于大致估算没问题。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long int
#define For(i,l,r) for(int i=l;i<=r;i++)
ll ans;
map<ll,ll>mp;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	For(a,0,60){//2^61>1e18
		For(b,0,37){//3^38>1e18
			For(c,0,25){//...
				For(d,0,22){//...
					ll t=pow(2,a);
					t*=pow(3,b);
					if(t>1e18)break;
					t*=pow(5,c);
					if(t>1e18)break;
					t*=pow(7,d);
					if(t>1e18)break;
					ll res=t;
					if(!mp[res]){
						mp[res]=1;
						ans++;
					}
				}
			}
		}
	}
	cout<<ans;
	return 0;
}
```

想到把这些可能点预处理保存下来再数位 dp。


考虑 $f(x)=0$ 很容易变出来，只要数字里存在偶数和 $5$，下一步就会乘出一个 $0$。而且经历那么多次操作的情况下，$0$ 更容易产生了。所以 $0$ 的情况我们选择用总数 $n$ 剔除 $1$ 到 $9$ 的情况。

删去所有最终值等于 $0$ 的节点。这个时候剩余节点数骤减到约有 $190$ 个，原来是约六万个。可以做了。

$dp\ _{位数,前一位数字,当前乘积}=符合条件的数字个数$

---


一些写的小 Trick。

判断 $2^a3^b5^c7^d$ 是否超出 $10^{18}$ 可以这样考虑。
$$2^a3^b5^c7^d \le 10^{18}$$
$$\lg{(2^a3^b5^c7^d)} \le \lg{10^{18}}$$
$$\lg{2^a}+\lg{3^b}+\lg{5^c}+\lg{7^d}\le 18$$
$$a\times \lg2+b\times \lg3+c\times \lg5+d\times \lg 7 \le 18$$

不用担心大数溢出。


数组有局限性，考虑 map 存答案。

```cpp
//数位DP递归函数：统计满足条件的数字个数
ll dfs(int p,int pre,bool lim,ll w){
	if(p==0){//位数为0时递归终止
		return w==1;//若剩余乘积为1（完全分解），计数1，否则0
	}
	if(!lim){//若不受上限限制且已计算过该状态
		if(dp[p][pre].find(w)!=dp[p][pre].end()){
			return dp[p][pre][w];//直接返回记忆化结果
		}
	}
	ll res=0;//计数结果
	int mx;//当前位的最大可取值
	if(lim)mx=num[p];//受限时，最大为n对应位的数字
	else mx=9;//不受限时，最大为9
	For(i,1,mx){//遍历当前位可能的取值（1-9，避免0）
    //因为0一乘过来就算出不合法状态0了
		if(w%i)continue;//若当前数字不能整除剩余乘积，跳过
		//递归计算下一位，更新限制状态和剩余乘积
		res+=dfs(p-1,i,(lim&&i==mx),w/i);
	}
	if(!lim)dp[p][pre][w]=res;//存储不受限状态的计算结果
	return res;//返回计数结果
}
```

$\operatorname{lim}$ 是一个布尔值，表示当前是否处于受限制状态。


$\operatorname{lim}=1$ 说明之前确定的高位数字与 $n$ 的高位完全相同，因此当前位的数字不能超过 $n$ 对应位的数字，否则整个数会大于 $n$。

$\operatorname{lim}=0$ 说明之前确定的高位数字已经小于 $n$ 的高位，因此当前位可以随便取，后续位也无需再受 $n$ 的限制。

因为受限制的状态 $\operatorname{lim}=1$ 是依赖于具体输入 $n$ 的，不同的 $n$ 有不同的数字位 $num_p$，无法通用。

而不受限制的状态 $\operatorname{lim}=0$ 是通用的。无论 $n$ 是什么，只要剩余 $p$ 位，前一位是 $pre$，目标乘积是 $w$，结果都相同，因此可以记忆化，避免重复算。


```cpp
#include<bits/stdc++.h>
using namespace std;
#define lg log10
#define ll long long
#define For(i,l,r) for(int i=l;i<=r;i++)
ll n;
ll qpow(ll a,ll b){
	ll res=1;
	while(b){
		if(b&1)res=res*a;
		a=a*a;
		b>>=1;
	}
	return res;
}
map<ll,ll>F;
ll f(ll x){
	ll res=1;
	while(x){
		res*=x%10;
		x/=10;
	}
	if(res<=9)return res;
	else return f(res);
}
vector<ll>G;
ll ans[10];
int num[20];
map<ll,ll>dp[20][10];
ll dfs(int p,int pre,bool lim,ll w){
	if(p==0){
		return w==1;
	}
	if(!lim){
		if(dp[p][pre].find(w)!=dp[p][pre].end()){
			return dp[p][pre][w];
		}
	}
	ll res=0;
	int mx;
	if(lim)mx=num[p];
	else mx=9;
	For(i,1,mx){
		if(w%i)continue;
		res+=dfs(p-1,i,(lim&&i==mx),w/i);
	}
	if(!lim)dp[p][pre][w]=res;
	return res;
}
void solve(){
	For(i,0,9)ans[i]=0;
	For(i,1,19)num[i]=0;
	cin>>n;
	ans[0]=n;
	ll x=n;
	int cnt=0;
	while(x){
		num[++cnt]=x%10;
		x/=10;
	}
	For(l,1,cnt){
		for(ll val:G){
			ans[F[val]]+=dfs(l,0,(l==cnt),val);
		}
	}
	For(i,1,9){
		ans[0]-=ans[i];
	}
	For(i,0,9)cout<<ans[i]<<" ";
	cout<<"\n";
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	For(a,0,60){
		For(b,0,37){
			For(c,0,25){
				For(d,0,22){
					if(a*lg(2)+b*lg(3)+c*lg(5)+d*lg(7)>18)continue;
					ll res=qpow(2,a)*qpow(3,b)*qpow(5,c)*qpow(7,d);
					ll ans=f(res);
					if(ans>0){
						G.push_back(res);
						F[res]=ans;
					}
				}
			}
		}
	}
	sort(G.begin(),G.end());
	int T;
	cin>>T;
	while(T--)solve();
	return 0;
}




```
