为什么我一月份看到这道题的时候没做，前几天这道题出到模拟赛成功把我击杀了。

## 思路
贪心一下，前 $K$ 个英雄激活攻击第 $K$ 个英雄身后第一只怪兽。

然后考虑优化。\
设第 $i$ 个英雄身后的怪兽属于 $g_i$ 组。\
因为集火，第 $i$ 只死亡的怪兽死于第 $iK$ 剑，最后一剑的位置是 $pos_i = ((iK - 1) \bmod H)+1$，此时已经过了 $\lfloor \frac{iK-1}{H} \rfloor$ 个完整轮，若 $g_i < pos_i$ 则怪兽本轮又攻击了一次。\
所以答案是 $\sum \left( \lfloor \frac{iK-1}{H}\rfloor + [g_i < pos_i] \right)$。

设 $s= \lfloor \frac{\sum m_i}{H}\rfloor$。\
前 $H$ 只怪兽构成一个基础块，可以算出 $\sum \lfloor \frac{iK-1}{H}\rfloor$ 和每个死亡位置的出现次数。\
$s$ 个完整块的贡献为 $ s\cdot \sum \lfloor \frac{iK-1}{H}\rfloor+ KH \cdot \frac{s(s-1)}{2}$。\
剩余 $\left(\sum m_i \right) \bmod H$ 只怪兽额外算。

复杂度 $O(H^2)$。
```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int n,m,k,ans,s,t,c[5005],f[5005];
signed main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin >> n >> k;
	for(int i=1,x;i<=n;i++){
		cin >> f[i];
		m+=f[i];//\sum m
	}
	s=m/n;
	for(int i=1;i<=n;i++){
		t+=(i*k-1)/n;//\sum \lfloor \frac{iK-1}{H}\rfloor
		c[(i*k-1)%n+1]+=s;//每个死亡位置的出现次数
	}
	ans=m+t*s+k*s*(s-1)/2*n;
	for(int i=s*n;i<m;i++){//额外块 
		ans+=((i+1)*k-1)/n;
		c[((i+1)*k-1)%n+1]++;
	}
	for(int i=1,j=1;i<=n;i++) while(j<=i&&f[i]){
		t=min(c[j],f[i]);
		f[i]-=t,c[j]-=t,ans-=t;//去除多余贡献 
		j+=(!c[j]);
	}
	cout << ans;
	return 0;
}
```
