看见还没有二分的题解，来一发。

---

讲个笑话，我场切这道题竟然是因为学校 OJ 数据太水，不过现在改过来了。

首先发现输入的 $t_i$ 可能有相等的，由于不可能有两列火车同时发车，我们把它变得递增。

考虑 DP，令 $f_i$ 代表前 $i$ 列火车回到 U 镇的最小时间。枚举上一次所有火车都回到 U 镇的是前 $j$ 列火车，从而在 U 镇和 L 镇发车的所需要的时间都是 $i-j-1$，路上的时间是 $2s$，并且第 $i$ 列火车在 U 镇发车的时间不能早于 $t_i$，得到：
$$f_i=\min\limits_{j<i}\{\max(f_j+i-j-1,t_i)+2s+i-j-1\}$$

时间复杂度 $O(n^2)$，70pts 代码：

```cpp

#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=2000005;
ll n,s,t[_],f[_],x,i,j;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>s;
	for(i=1;i<=n;i++)cin>>x,f[i]=1e18,t[i]=max(t[i-1]+1,x);
	for(i=1;i<=n;i++)
		for(j=0;j<i;j++)f[i]=min(f[i],max(f[j]+i-j-1,t[i])+2*s+i-j-1);
	cout<<f[n]<<'\n';
	return 0;
}
```

考虑优化。改变一下式子，有
$$f_i=\min\limits_{j<i}\{\max(f_j-j,t_i-i+1)-j\}+2s+2i-2$$

因为每增加一列火车，我们要么多跑一个来回，造成 $2s$ 的增量，要么依附于前面的火车组，在 U 镇和 L 镇发车时各有至少 $1$ 的增量，从而有 $\forall i,f_i\ge f_{i-1}+2$。所以我们知道 $f_j-j$ 单调递增且 $f_j-2j$ 单调不降。这样我们二分出使得 $f_e-e\le t_i-i+1$ 的最大的 $e$。

对于 $\le e$ 的贡献点 $j$，
$$\begin{aligned}f_i&=\min\limits_{j\le e}\{t_i-i+1-j\}+2s+2i-2\\&=t_i-i+1-e+2s+2i-2\end{aligned}$$
对于 $>e$ 的贡献点 $j$，
$$\begin{aligned}f_i&=\min\limits_{j>e}\{f_j-j-j\}+2s+2i-2\\&=f_{e+1}-2(e+1)+2s+2i-2\end{aligned}$$
于是我们就有：
$$f_i=\min(t_i-i+1-e,f_{e+1}-2(e+1))+2s+2i-2$$

时间复杂度 $O(n\log n)$，100pts 代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const ll _=2000005;
ll n,s,t[_],f[_],x,i,l,r,z,e;
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	cin>>n>>s;
	for(i=1;i<=n;i++)cin>>x,f[i]=1e18,t[i]=max(t[i-1]+1,x);
	for(i=1;i<=n;i++){
		for(l=e=0,r=i-1;l<=r;)z=l+r>>1,f[z]-z<=t[i]-i+1?e=z,l=z+1:r=z-1;
		f[i]=min(t[i]-i+1-e,f[e+1]-2*(e+1))+2*s+2*i-2;
	}
	cout<<f[n]<<'\n';
	return 0;
}
```
