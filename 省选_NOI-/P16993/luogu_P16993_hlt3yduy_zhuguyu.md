## 思路
本题解模仿 NOIP2024 某题解的格式，依次打开折叠框，提示由浅入深，下面的“最高分”指代的是除 Julia 之外的最高分。  
如何贪心：
::::info[提示]
求出 Julia 保证能领先多久，即要让 Julia 处于最坏情况下能领先多久，如何让 Julia 处于最坏情况。
::::
::::success[答案]
Julia 如果赢了，他和其他任何人分数的差值要么变大，要么不变，显然没有任何意义，因此 Julia 每一把都得输
::::
::::info[提示]
在 Julia 每一把都赢的情况下，如何让其他人尽量追上 Julia。
::::
::::success[答案]
每次让最高分的人中的一半（向上取整）输掉，让其他所有人赢，这样一定是最优的。
::::
怎么实现：
::::info[提示]
注意到答案只和差值有关，因此，所有人减一分之后对答案没有影响。在每一轮后，所有人减一分，输的人会怎样，赢的人会怎样，最高分的人数和分数会怎么变化？
::::
::::success[答案]
显然，所有人减一分之后，输的人减了一分，赢的人分不变，同时，由前面可知，每次会保留一半（向下取整）的最高分，进一步可得，在 $\lfloor\log_2 x\rfloor + 1$ 轮之后，所有最高分的人会减一分，其他人不变。并且此时 Julia 会减少 $\lfloor\log_2 x\rfloor + 1$ 分（因为他每一把都输）
::::
::::info[提示]
那么最终什么时候最高分会比 Julia 高。
::::
::::success[答案]
我们可以发现这是一个追及问题，设 Julia 分数为 $n$ 最高分的人数为 $x$ 人，最高分为 $m$ 每 $\lfloor\log_2 x\rfloor+1$ 轮可以追 $\lfloor\log_2 x\rfloor$ 分，若剩余不足 $\lfloor\log_2 x\rfloor+1$ 轮，每一轮就能追一分，所以需要   
$$\left\lfloor\dfrac{n-m}{\lfloor\log_2 x\rfloor}\right\rfloor\cdot\left(\lfloor\log_2 x\rfloor+1\right)+(n-m)\bmod\lfloor\log_2 x\rfloor$$
轮后才能追上
::::
::::warning[问题]
如果最高分的人的分数一直减一，会减到比其他人小，从而产生错误，如何解决？
::::

::::success[解决]
当最高分的人减到次高分的时候，我们把次高分的人加入最高分即可，我们可以开始时直接给所有人的分数排序。设最高分与次高分之差为 $d$ 每次让所有最高分的人减到次高分所需轮数为 $d(\lfloor\log_2 x\rfloor+1)$ 显然这个操作至多进行 $n$ 次，之后问题就解决了。
::::
## 代码
::::success[代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
ll n,a[1145140],k,mx,cnt,ans,lg[1145140];
bool cmp(ll x,ll y){return x>y;}
int main(){
	ios::sync_with_stdio(0),cin.tie(0);
	cin>>n>>k;
	for(int i=1;i<=n;i++) lg[i]=lg[i/2]+1;//预处理floor(log_2x)+1
	for(int i=1;i<n;i++) cin>>a[i];
	sort(a+1,a+n);
	ll now=n-1,mx=a[n-1],cnt=1;//a[now-1]即为次大值,cnt为最大值个数
	while(now>1){
		while(a[now-1]==mx&&now>1) now--,cnt++;//如果最大值等于次大值，则次大值变小，最大值个数增加
		ll x=(mx-a[now-1])*lg[cnt];
		if(k-x>=a[now-1]){//如果把所有最大值变成次大值依旧追不上，那就把所有最大值变成次大值
			ans+=x;
			k-=x;
		}
		else{
			ans+=(k-mx)/(lg[cnt]-1)*lg[cnt];
			ans+=(k-mx)%(lg[cnt]-1);//如果能追上，使用追及问题公式
			break;
		}		
		mx=a[now-1];
	}
	if(now==1){
		ans+=(k-mx)/(lg[cnt]-1)*lg[cnt];
		ans+=k%(lg[cnt]-1);//如果全都变成最小值了还没追上，把所有的下注者都变小，使用追及问题公式
	}
	cout<<ans;
	return 0;
}

```

::::
