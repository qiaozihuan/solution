## 题面解释：
$n$ 个独立事件，第 $i$ 个成功概率为 $p_i$，找一个区间 $[l,r]$ 最大化恰好 $1$ 个事件成功的概率。
## 思路分析：
这是斜率优化经典问题。

假设我们已经选定了一个区间 $[l,r]$，则答案为：
$$(\prod_{i=l}^{r}1-p_i)\times(\sum^{r}_{i=l}\frac{p_i}{1-p_i})$$
分别做前缀积 $m$ 和前缀和 $s$，即为：
$$\frac{m_r}{m_{l-1}}\times(s_r-s_{l-1})$$
当我们选定 $1$ 个 $r$ 时，如果从 $j+1$ 转移比从 $k+1$ 转移优（$j<k$），则：
$$\frac{m_r}{m_j}\times(s_r-s_j)>\frac{m_r}{m_k}\times(s_r-s_k)$$
$$\frac{s_r-s_j}{m_j}>\frac{s_r-s_k}{m_k}$$
$$m_j\times s_k-m_k\times s_j>m_j\times s_r-m_k\times s_r$$
$$\frac{m_j\times s_k-m_k\times s_j}{m_j-m_k}>s_r$$
由于 $s$ 具有单调性，单调队列维护下凸壳即可。时间复杂度 $O(n)$。
## AC Code:
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ld long double
const int N=1e6+10;
int n,q[N],l=1,r=1;
ld p[N],s[N],m[N],ans;
ld K(int x,int y){
	return(m[x]*s[y]-m[y]*s[x])/(m[x]-m[y]);
}
signed main(){
	cin>>n,m[0]=1;
	for(int i=1,x;i<=n;i++)
		cin>>x,p[i]=x/1000000.0,
		m[i]=m[i-1]*(1-p[i]),
		s[i]=s[i-1]+p[i]/(1-p[i]);
	for(int i=1;i<=n;i++){
		while(l<r&&K(q[l],q[l+1])<s[i])l++;
		ans=max(ans,m[i]/m[q[l]]*(s[i]-s[q[l]]));
		while(l<r&&K(q[r-1],q[r])>K(q[r],i))r--;
		q[++r]=i;
	}
	cout<<(int)(ans*1000000);
	return 0;
}
```
完结撒花！！！
