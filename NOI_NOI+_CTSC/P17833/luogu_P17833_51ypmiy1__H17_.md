省流：切了，拿下 WC 了。

## 题目分析

考虑正着贪心跳得到一个序列、反着也类似的获取一个序列。中间有一个位置不同且差是 $1$ 就合法。

:::info[证明]{open}
首先你需要一个最短的序列，所以你容易想到贪心的跳，每次跳到距离不超过 $d$ 最远的位置。

考虑存在超过 $1$ 个路径的一个充分条件：字典序最小的路径和字典序最大的路径不同。因此也就有了需要倒着类似贪心获得一个字典序最小的序列。

这两个序列差距肯定不能太大，不然就有不止两个了（我们只需要证明除了这两个字典序最大最小的，不存在其它的就行了）。同时考虑对于一个位置，如果差超过 $1$，这两个数是 $u,v(u<v)$，那可以选择跳到 $v-1$ 然后沿着这个字典序小的走，这样就找到了一个字典序在中间的了。如果有至少两个位置都不同，肯定有 $2^2=4$ 种，抛开字典序最大的和最小的还有 $2$ 种。

因此证明了肯定是贪心正着跳倒着跳序列不同位置只有一个，并且差是 $1$。
:::

预处理出来 $i$ 暴力跳的下一个和上一个记为 $nxt_i,pre_i$，这个可以直接双指针。

定义 $f_i$ 为以 $i$ 结尾，反着走和正着走一致的方案数，类似的也定义 $g_j$ 表示以 $j$ 开头的这个东西。

考虑怎么转移 $f_i$，这分了三种情况（$g$ 类似，就不讲了）：
1. 这个序列只有 $i$（这个显然就一种）；
2. 这个序列是从 $t$ 直接跳到 $i$ 的到的（$pre_{i+1}-pre_i-1$ 种，因为要求 $nxt_t=i,pre_i<t$）；
3. 这个序列从 $f_{pre_i}$ 转移得到（因为并非第一个，所以一定要求 $nxt_{pre_i}=i$）。

（我场上没发现开头的情况限制更松，调了 $2.5$ 小时。）

考虑枚举 $u,v$ 表示不同的位置（$v-u=1$），对序列中不同的是这两个数的点对计数。设 $u,v$ 两侧最近的两个点是 $i,j$，分类讨论 $i,j$ 是否是起点终点（这个需要分讨的原因类似 $f,g$）。如果是，可以列出来取值范围（起点的 $i$ 不要求 $i=pre_u$，只要求 $nxt_i=v$，另一边类似）；否则方案数是 $f_i$ 或 $g_j$。

可能还有一些细小边界在代码里我没有陈述，大家写代码的时候还是仔细思考一下细节吧。感觉这个做法有点复杂了，不过不管了。

单组测试数据时间是 $O(n)$ 的。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
constexpr int N=2e6+1,Inf=0x3f3f3f3f3f3f3f3f;
__inline void read(int&x){
	char ch=getchar();
	int fl=1;
	x=0;
	while(!isdigit(ch)){
		if(ch=='-')
			fl=-1;
		ch=getchar();
	}
	while(isdigit(ch))
		x=(x<<3)+(x<<1)+(ch^48),ch=getchar();
	x*=fl;
	return;
}
__inline void write(int x){
	if(x>=10){
		write(x/10);
		x%=10;
	}
	putchar(x^48);
	return;
}
__inline void writeln(int x){
	write(x);
	putchar('\n');
	return;
}
int Id,T,n,d,a[N],pre[N],nxt[N],f[N],g[N],ans;
void clear(){
	ans=0;
	return;
}
void task(){
	clear();
	read(n),read(d);
	for(int i=1;i<=n;i++)
		read(a[i]);
	for(int i=1,j=1;i<=n;i++){
		while(j<n&&a[j+1]-a[i]<=d)
			j++;
		nxt[i]=j;
	}
	for(int i=n,j=n;i>=1;i--){
		while(j>1&&a[i]-a[j-1]<=d)
			j--;
		pre[i]=j;
	}
	for(int i=1;i<=n;i++){
		f[i]=1;
		if(pre[i]==i)
			continue;
		f[i]+=pre[i+1]-pre[i]-1;
		if(nxt[pre[i]]==i)
			f[i]+=f[pre[i]];
		else
			f[i]++;
	}
	for(int i=n;i>=1;i--){
		g[i]=1;
		if(nxt[i]==i)
			continue;
		g[i]+=nxt[i]-nxt[i-1]-1;
		if(pre[nxt[i]]==i)
			g[i]+=g[nxt[i]];
		else
			g[i]++;
	}
	for(int u=1,v=2,li,ri,lj,rj,icnt,jcnt,fli,flj;v<=n;u++,v++){
		li=pre[v],ri=min(pre[v+1],u)-1,lj=max(nxt[u-1],v)+1,rj=nxt[u];
		if(nxt[u]<v||u<pre[v]||li>ri||lj>rj)
			continue;
		fli=(li<=pre[u]&&pre[u]<=ri),flj=(lj<=nxt[v]&&nxt[v]<=rj);
		icnt=(ri-li+1-fli)+fli*f[pre[u]],jcnt=(rj-lj+1-flj)+flj*g[nxt[v]];
		ans+=icnt*jcnt;
	}
	return writeln(ans);
}
string program(){
	cin.tie(nullptr)->ios::sync_with_stdio(0);
	for(read(Id),read(T);T;T--)
		task();
	return"H17"; 
}
string H17=program();
signed main(){
	return 0;
}
```
