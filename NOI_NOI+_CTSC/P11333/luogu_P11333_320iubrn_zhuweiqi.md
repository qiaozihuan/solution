NOIP 前来写篇题解积累 RP。

考虑朴素 dp：

设 $f_i$ 为前 $i$ 个人手机充完电后他们的总排队时间与后 $n-i$ 个人到目前的排队时间之和，这么定义是除去后效性，记 $f_0=0$，显然有个至少 $O(n^2)$ 的 dp：$f_i=\min_{j=0}^{i-1} f_j+(n-j)\times\max_{k=j+1}^{i}t_k$。这坨玩意儿我可不想处理。。。

我们可以考虑贪心先把那个 $\max$ 优化掉。先观察 $t$ 数组中两个相邻元素的关系，注意到如果 $t_i>t_{i+1}$，那么 $t_i$ 和 $t_{i+1}$ 必定被分配到同一组，这个很显然。然后，重复以上过程，我们就可以将原数组缩成一个**递增序列**，当然新的 $t$ 数组就要有对应的人数了，记为 $c$。例如对于原序列 $[2,1,5,3,4]$ 而言，缩完后的 $t$ 数组为 $[2,5]$，$c$ 数组为 $[2,3]$。

记 $sc$ 数组为 $c$ 数组的前缀和数组，现在我们可以得到一个略微简短一些的动态转移方程式：$f_i=\min_{j=0}^{i-1} f_j+(sc_n-sc_j)\times t_i$，将含未知量 $j$ 的单项式分离可得：$f_i=\min_{j=0}^{i-1} f_j+sc_n\times t_i-sc_j\times t_i$，显然斜率优化 dp。~~为了切这道题我还专门花一小时去学了斜率优化 dp。~~

综上，时间复杂度 $O(n)$，代码也极短：


```cpp
#include<bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=1e6+2;
ll t[N],c[N],f[N],sc[N];
int q[N];
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	int n,m;
	cin>>n;
	for(int i=1;i<=n;i++) cin>>t[i];
	t[1]=t[1],c[1]=1,m=1;
	for(int i=2;i<=n;i++){
		if(t[m]>=t[i]) c[m]++;
		else {
			t[++m]=t[i];
			c[m]=1;
		}
	}
	n=m;
	for(int i=1;i<=n;i++) sc[i]=sc[i-1]+c[i];
	int head=1,tail=1;
	f[0]=sc[0]=0;
	for(int i=1;i<=n;i++){
		int k=t[i];
		while(head<tail && (f[q[head+1]]-f[q[head]])<k*(sc[q[head+1]]-sc[q[head]])) head++;
		f[i]=-sc[q[head]]*t[i]+f[q[head]]+sc[n]*t[i];
		while(head<tail && (f[q[tail]]-f[q[tail-1]])*(sc[i]-sc[q[tail]])>(f[i]-f[q[tail]])*(sc[q[tail]]-sc[q[tail-1]])) tail--;
		q[++tail]=i;
	}
	cout<<f[n];
	return 0;
}
```
