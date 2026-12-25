# P12615 [RMI 2023] Heroes 题解
:::info[前言]
[**题目传送门。**](https://www.luogu.com.cn/problem/P12615)

模拟赛 T4，考场上发现比前两道题可做多了，以为题目顺序放反了，想了半天没想出来，出来后发现原来是模拟赛难度提升了。

浪费我这么长时间，必须来补一发题解。
:::
## 思路
显而易见的是，英雄应该优先集火同一个怪兽。

若 $k=1$，我们发现每个英雄攻击他之后的第一个怪兽即可最优。

若 $k=2$，如果还像刚才那样处理，那么每个首先被攻击的怪物第二轮才会死亡，没有充分利用每次攻击。

此时如果我们让第一个英雄攻击第二个英雄后的怪物，那么第二个英雄也攻击它就可在它造成伤害贡献之前击败。

而 $k>2$ 时，也可同理让前 $k$ 个英雄攻击同一个怪物，此时答案为最优。

这时候我们就能写出来一个 $O(HM)$ 的算法，但是注意到 $M\le10^9$，显然是过不了的，只能通过前三组测试点。
## 优化
固定了攻击目标间隔后，可以发现每相隔 $nk$ 次攻击的目标就会重复循环，此时每个循环中怪物的伤害贡献成等差数列，容易求和。

当一次循环结束后，此时我们需要将一段连续怪物数量过少的段全部消除，以开启下一次循环，此时暴力模拟即可。

每一次消除一段怪物后，我们应该对英雄重定向至新的攻击目标。要注意的是：**当英雄越过第一个英雄与最后一个英雄的分界去攻击，会导致怪物的伤害贡献改变**。
## 代码
易错点：要注意暴力枚举时仍然要注意攻击越过分界的情况。
:::success[code]
```cpp line-numbers
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int inf = 1e18+9;
int n/*(题目中的h)*/,k,ans,m[3009],
t/*time(轮数)*/,now/*当前英雄*/,to[3009]/*进攻目标*/,cnt[3009]/*目标被进攻数*/;
bool find_attack(){		//寻找每个人进攻目标所在的怪物段
	int x=-1;
	for(int i=0;i<n;i++)
		if(m[i]){
			x=i;
			break;
		}
	if(x==-1)return false;		//所有怪物都被消灭
	for(int i=n-1;i>=0;i--){
		if(m[i])x=i;
		to[i]=x;
	}
	return true;
}
signed main(){
	cin>>n>>k;
	for(int i=0;i<n;i++)cin>>m[i];
	now=(k-1)%n;
	t=(k-1)/n;
	while(find_attack()){
		fill(cnt,cnt+n,0);
		for(int i=0;i<n;i++){
			int tmp=(now+i*k)%n;
			cnt[to[tmp]]++;		//统计目标被进攻数
		}
		int tmp=inf;
		for(int i=0;i<n;i++)
			if(cnt[i])tmp=min(tmp,m[i]/cnt[i]);		//计算当前循环轮数
		bool flag=false;		//是否有某个英雄后的怪物在当前轮全部被杀死
		if(tmp>=1){		//计算本轮循环贡献
			for(int i=0;i<n;i++){
				int atk1=(now+i*k)%n;		//英雄攻击怪物
				int atk2=t+(now+i*k)/n;		//怪物攻击英雄
				if(to[atk1]<atk1)atk2++;		//当前英雄的攻击越过了n与1的分界
				m[to[atk1]]-=tmp;
				ans+=(atk2+atk2+k*(tmp-1))*tmp/2;		//贡献
				if(!m[to[atk1]])flag=true;
			}
			t+=k*tmp;
		}
		while(!flag){		//暴力枚举，消掉一段怪物以开启下一个循环
			m[to[now]]--;
			if(!m[to[now]])flag=true;
			ans+=to[now]<now?t+1:t;		//原理同40行
			t+=(now+k)/n;
			now=(now+k)%n;
		}
	}
	cout<<ans<<endl;
	return 0;
}
```
:::
时间复杂度分析：  
循环内为 $O(H)$。  
一次循环可以将 $i\in[0,H-1]$ 的一个 $m_i$ 变为 $0$，所以最多循环 $H$ 次。  
总复杂为 $O(H^2)$，可以通过此题。
