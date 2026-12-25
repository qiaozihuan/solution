# 题意

有两个点 $A$ 和 $B$ 在无限长的数轴上移动，速度均为 $1$ 单位/秒。$A$ 初始在位置 $1$，每移动 $a_1$ 秒休息 $b_1$ 秒；$B$ 初始在位置 $0$，每移动 $a_2$ 秒休息 $b_2$ 秒。$B$ 不能越过 $A$，即如果 $B$ 某一秒处于移动状态，但 $A$ 在其前方一个单位的位置静止，那么 $B$ 这一秒不会移动。

给定 $a_1, b_1, a_2, b_2$ 的值（值域为 $V$），$q$ 次询问某一秒时 $B$ 的位置。

# Sol

首先我们注意到 $A$ 的位置可直接计算：设 $T$ 为当前时间，$A$ 的移动周期为 $a_1 + b_1$，在周期内前 $a_1$ 秒移动，因此 $A$ 的位置为：

$1 + \left\lfloor \frac{T}{a_1 + b_1} \right\rfloor \times a_1 + \min(T \bmod (a_1 + b_1), a_1)$，这是好求的（实际后面用不上）。

为求 $B$ 的位置，需计算 $A$ 与 $B$ 之间的距离 $d$。定义序列 $t$：第 $i$ 秒时：
- 如果 $A$ 在移动且 $B$ 不在移动，则 $t_i = 1$。
- 如果 $B$ 在移动且 $A$ 不在移动，则 $t_i = -1$。
- 否则 $t_i = 0$。

维护距离 $d$，初始为 $1$。每秒更新 $d = \max(d + t_i, 1)$。最终 $B$ 的位置为 $A$ 的位置减去 $d$。

由于 $A$ 和 $B$ 的运动状态存在周期，设 $L = \operatorname{lcm}(a_1 + b_1, a_2 + b_2)$，则序列 $t$ 以 $L$ 为周期。预处理一个周期内的序列 $t$。对于询问，先跳过完整周期，再处理剩余部分。

接着发现可以优化周期处理：序列 $t$ 的变化（即 $t_i$ 值的改变）只发生在点 $A$ 或点 $B$ 的运动状态改变的时刻。这是因为 $t_i$ 完全由 $A$ 和 $B$ 的移动状态决定：只有当 $A$ 或 $B$ 从移动变为休息或从休息变为移动时，$t_i$ 的值才可能改变。

点 $A$ 的运动状态周期为 $a_1 + b_1$ 秒，其中移动 $a_1$ 秒后休息 $b_1$ 秒。因此，$A$ 的状态改变发生在以下时间点：
- $t = k \cdot (a_1 + b_1)$：每个周期开始，$A$ 开始移动（其中 $k$ 为非负整数）。
- $t = k \cdot (a_1 + b_1) + a_1$：每个周期内移动结束，$A$ 开始休息。

类似地，点 $B$ 的运动状态周期为 $a_2 + b_2$ 秒，其中移动 $a_2$ 秒后休息 $b_2$ 秒。因此，$B$ 的状态改变发生在以下时间点：
- $t = m \cdot (a_2 + b_2)$：每个周期开始，$B$ 开始移动（其中 $m$ 为非负整数）。
- $t = m \cdot (a_2 + b_2) + a_2$：每个周期内移动结束，$B$ 开始休息。

利用这一性质，序列 $t$ 的值只在关键点变化（如 $k(a_1 + b_1),k(a_1 + b_1) + a_1,k(a_2 + b_2),k(a_2 + b_2) + a_2$ 等）。将周期离散化为关键点序列，预处理前缀和信息，从而快速计算任意时间的 $d$。将整个时间序列离散化为关键点序列，预处理每个关键点位置的前缀和，从而高效回答查询。关键点的数量远少于总秒数（关键点数量为 $O(V)$），使得算法时间复杂度为 $O(V + q \log V)$。

实际实现时我们会发现，需要区分第一个周期和后续周期：

因为，初始时，点 $A$ 在位置 $1$，点 $B$ 在位置 $0$，距离为 $1$。点B可能在某些时刻被阻塞（因为距离为 $1$ 且点 $A$ 静止）。

但随着时间推移，点 $A$ 通常移动得更多（因为起点领先），距离 $d$ 可能会增加。一旦距离 $d$ 的最小值大于 $1$，点 $B$ 就不再被阻塞，运动状态完全由周期性决定。

即使距离 $d$ 的最小值等于 $1$，但由于运动状态的周期性，在超周期 $T$ 结束时，系统状态（包括距离和运动状态）会与周期开始时相同，从而后续周期重复第一个超周期的行为。

因此，经过第一个超周期 $T$ 后，点A和点B的相对位置和距离变化模式会达到一种稳定状态。

我们也不用维护 $d$ 了，直接维护每个周期前缀和，对于加到这里前缀和小于 $0$ 的情况，就在这段中间剖开开一段为 $0$ 的，这样处理后对于查询二分就可以了。

- 时间复杂度：$O(V + q \log V)$。

# Code

```cpp
#include<bits/stdc++.h>
#define ll long long 
using namespace std;
inline ll read(){
    ll x=0; int f=1; char c=0;
    while(!isdigit(c)){
        if(c=='-') f=-1;
        c=getchar();
    }
    while(isdigit(c)){
        x=(x<<3)+(x<<1)+(c-'0');
        c=getchar();
    }
    return x*f;
}
const int N=1e7+10,mod=998244353;
ll a1,b1,a2,b2;
int n,q;
int m,len[N],cnt;
ll pos[N];
bool num1[N],num2[N];
ll pos2[N];
int len2[N],cnt2;
bool num3[N],num4[N]; 
ll sum[N],sum2[N];
inline void solve(){
	m=cnt=cnt2=0;
	a1=read(),b1=read(),a2=read(),b2=read(),n=read();
	for(int i=0;i<a1+b1;i++)
		pos[++m]=(a2+b2)*i+a2,pos[++m]=(a2+b2)*(i+1);
	for(int i=0;i<a2+b2;i++)
		pos[++m]=(a1+b1)*i+a1,pos[++m]=(a1+b1)*(i+1);
	sort(pos+1,pos+m+1);
	m=unique(pos+1,pos+m+1)-pos-1;
	num1[0]=1,num2[0]=1;
	ll now=0;
	int op1=1,op2=1;
	for(int i=1;i<=m;i++){
		len[++cnt]=pos[i]-pos[i-1];
		num1[cnt]=op1;
		num2[cnt]=op2;
		now+=num1[cnt]*len[cnt]-num2[cnt]*len[cnt];
		if(now<0){
			len[cnt]+=now;
			if(!len[cnt]) cnt--;
			len[++cnt]=-now;
			num1[cnt]=0,num2[cnt]=0;
			now=0;
		}
		if(pos[i]%(a1+b1)==a1 || pos[i]%(a1+b1)==0) op1^=1;
		if(pos[i]%(a2+b2)==a2 || pos[i]%(a2+b2)==0) op2^=1;
	}
	for(int i=1;i<=m;i++){
		len2[++cnt2]=pos[i]-pos[i-1];
		num3[cnt2]=op1;
		num4[cnt2]=op2;
		now+=num3[cnt2]*len2[cnt2]-num4[cnt2]*len2[cnt2];
		if(now<0){
			len2[cnt2]+=now;
			if(!len2[cnt2]) cnt2--;
			len2[++cnt2]=-now;
			num3[cnt2]=0,num4[cnt2]=0;
			now=0;
		}
		if(pos[i]%(a1+b1)==a1 || pos[i]%(a1+b1)==0) op1^=1;
		if(pos[i]%(a2+b2)==a2 || pos[i]%(a2+b2)==0) op2^=1;
	}
	for(int i=1;i<=cnt;i++)
		sum[i]=sum[i-1]+len[i]*num2[i],pos[i]=pos[i-1]+len[i];
	for(int i=1;i<=cnt2;i++)
		sum2[i]=sum2[i-1]+len2[i]*num4[i],pos2[i]=pos2[i-1]+len2[i];
	while(n--){
		ll p=read();
		ll ans=0;
		if(p<=pos[cnt]){
			int s=upper_bound(pos+1,pos+cnt+1,p)-pos-1;
			ans+=sum[s];
			if(num2[s+1]) ans+=(p-pos[s]);
		}
		else{
			ans+=sum[cnt];
			p-=pos[cnt];
			ans+=(sum2[cnt2]*(p/pos2[cnt2]));
			p%=pos2[cnt2];
			int s=upper_bound(pos2+1,pos2+cnt2+1,p)-pos2-1;
			ans+=sum2[s];
			if(num4[s+1]) ans+=(p-pos2[s]);
		}
		printf("%lld\n",ans);
	}
}
int main(){
	int t=read();
	while(t--) solve();
	return 0;
}
```
