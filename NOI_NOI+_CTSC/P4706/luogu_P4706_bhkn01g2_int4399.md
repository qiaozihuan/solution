题意：有 $n$ 堆石子 $a$，你可以进行 $(x,y,z)$ 的操作，表示令 $a_x\gets a_x-z,a_y\gets a_y+z$，需要满足：$z\in[1,a_x],a_x=p\times a_y$，其中 $p$ 是素数。

Nim 游戏经典结论：有 $n$ 堆石子 $a$，两人轮流取其中一堆任意个，不能取的输。先手必胜当且仅当 $\bigoplus\limits_{i=1}^n a_i\ne 0$。

::::info[证明]

考虑归纳，设 $SG=\bigoplus\limits_{i=1}^n a_i$。每次操作相当于让 $SG\gets SG\oplus a_i\oplus (a_i-x)$。

- 当 $\max a=0$ 时，先手必败，此时 $SG=0$。
- 当 $SG\ne 0$ 时，存在一个后继满足 $SG=0$，考虑构造：我们找到 记 $SG$ 的二进制最高位是 $d$，那么显然存在一个 $a_i$ 满足 $d$ 位是 $1$，那么这个 $a_i$ 满足 $a_i\oplus SG<a_i$ （最高位消没了），那么我们取走 $a_i-(a_i\oplus SG)$ 即可让 $SG\gets 0$。
- 对于 $SG=0$ 的局面，我们无论如何不存在一个**正整数** $x$ 满足 $a_i\oplus (a_i-x)=0$，因此 $SG=0$ 的后继局面都满足 $SG\ne 0$。

以上满足公平组合游戏必胜态和必败态的定义，得证。
::::

令 $a_i=\prod\limits_{j=1}^k p_j^{q_j},pre_i=k,s_i=\sum q$，那么每次我们相当于在 $s_i$ 的奇偶层之间转移，等价于一个阶梯 Nim。

我们只取 $s_i$ 为奇数的石子做一个 Nim 游戏，这两者显然等价。
::::info[证明]
必胜局面显然操作等价，必败局面即使你把一个偶数层的挪到奇数层，对方可以再移走，状态不变，
::::

问题变为第一步随便操作有多少种情况使得 $SG=0$。

我们枚举原问题偶数的 $x$，首先若 $SG=0$，那么显然答案为 $0$。

- 若 $a_i>SG\oplus a_i$，显然随便操作 $a_i$ 即可，答案加上 $pre_i$。
- 否则我们可以从后面搬过来一些东西满足这个限制，即在后面找一个 $y$ 满足 $a_y\ge (SG\oplus a_i-a_i)$，贡献即为这样的 $y$ 的个数。

最后答案乘上总方案数的逆元即可，总复杂度是埃氏筛复杂度 $O(n\log \log n)$。

```
#include<bits/stdc++.h>
using namespace std;
const int N=1e6+5,P=998244353;
int n,a[N],cnt,pri[N],s[N],f,pre[N],p,q;
int qmi(int a,int b,int res=1){for(;b;b>>=1,a=1ll*a*a%P)if(b&1) res=1ll*res*a%P;return res;}
void init(){
	for(int i=2;i<=n;i++){
		if(!s[i]) pre[i]=s[i]=1,pri[++cnt]=i;
		for(int j=1;pri[j]*i<=n;j++){s[pri[j]*i]=s[i]+1;if(i%pri[j]==0){pre[i*pri[j]]=pre[i];break;}pre[i*pri[j]]=pre[i]+1;}
	}
}void add(int &x,int y){x+=y;if(x>=P) x-=P;} 
int main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>n,init();
	for(int i=1;i<=n;i++) cin>>a[i],f^=s[i]&1?a[i]:0,add(p,1ll*pre[i]*a[i]%P);
	for(int i=1;i<=n;i++)if(s[i]&1&&f){
		int x=f^a[i];
		if(x<a[i]) add(q,pre[i]);
		else for(int j=1;i*pri[j]<=n;j++)if(a[i*pri[j]]>=x-a[i]) add(q,1);
	}
	return cout<<1ll*qmi(p,P-2)*q%P,0;
}
```
