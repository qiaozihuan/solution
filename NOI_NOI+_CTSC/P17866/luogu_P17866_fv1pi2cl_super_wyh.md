# 前置知识
前缀异或有一个非常好的性质：

$$\bigoplus_{i=1}^n i=\begin{cases}
  n & n \bmod 4=0\\
  1 & n \bmod 4=1\\
  n+1 & n \bmod 4=2\\
  0 & n \bmod 4=3
\end{cases}$$

对于任意正整数 $a,b,n$，都有 $(a\oplus b)\times 2^n=(2^n\times a)\oplus (2^n \times b)$，相当于左移 $n$ 位，异或是按位操作，左移只把所有二进制位平移，不会把不同位置的比特混在一起，所以左移和异或可以交换顺序。

根据欧拉函数是积性函数，所以，当 $x$ 为奇数的时候，$\varphi(2x)=\varphi(2)\times \varphi(x)=\varphi(x)$。此外，当 $x$ 为质数的时候，$\varphi(x)=x-1$（除 $x$ 以外的任意小于 $x$ 的正整数与 $x$ 都互质）。

另外，令 $k$ 为正整数，则有 $\displaystyle\varphi(2^k)=\sum_{i=1}^{2^k} [\gcd(i,2^k)=1]=\sum_{i=1}^{2^k}[\gcd(i,2)=1]$（$[]$ 为艾弗森括号），即 $\displaystyle\varphi(2^k)=\frac{2^k}{2}=2^{k-1}$。
# 思路
根据 [Nim](https://www.luogu.com.cn/problem/P2197) 游戏套路，在此题目中，如果 $\displaystyle\bigoplus_{i=1}^n i=0$ 的话，先手必败，即后手必胜，即宁宁赢。

下文令 $g(x)=x\oplus \varphi(x)$。

分类讨论：

- 显然，$n=1$ 时无解，异或和为 $1$，先手必胜，宁宁不可能赢。

- $n$ 是奇数，且 $n>1$。
  1.  $n\bmod 4=1$ 时，异或和为 $1$，此时**只**需要从闭区间 $[2,n]$ 选**一个**数 $x$ 出来，将其替换成 $\varphi(x)$，替换后异或和变为 $1\oplus x\oplus\varphi(x)=g(x)\oplus 1$，让更改后的总异或值 $g(x)\oplus 1=0$，即 $g(x)=1$，试根法得到 $x$ 可以等于 $3$，此时 $n$ 一定大于 $3$，所以一定满足。
  
  2. $n\bmod 4=3$，此时 $\displaystyle\bigoplus_{i=1}^n i$ 直接就是 $0$，所以操作 $0$ 次。

- $n$ 是偶数，最麻烦的一种情况：

  为简化问题，**我们假定答案序列是互不相同的。**
  ::::info[$n=2$]
  答案为：
  ```
  1
  2
  ```
  ::::

  ::::info[$n=4$]
  答案为：
  ```
  3
  4 2 3
  ```
  ::::

  ::::info[$n=6$]
  答案为：
  ```
  2
  4 3
  ```
  ::::

  ::::info[$n\ge 8$]

  原题相当于选出不超过 $10$ 个数字，使得它们的 $g$ 值异或和与 $\displaystyle\bigoplus_{i=1}^n i$ 异或后为 $0$。

  令 $\displaystyle U=\bigoplus_{i=1}^ni=\begin{cases}n & n\bmod 4=0\\ n+1 & n\bmod 4=2\end{cases}$。

  我们先考虑 $U$ 的二进制，为了防止后续操作出现大于 $n$ 的情况，我们先消掉第一个为 $1$ 的位置 $x=2^{\lfloor \log_2 U\rfloor}$，根据 $\varphi(2^k)=2^{k-1}$（$k$ 是任意正整数），$\varphi(x)=2^{\lfloor \log_2 U\rfloor-1}$，此时我们将 $x$ 加入操作序列，令新的 $U$ 为 $V$，则 $V=U\oplus g(x)=U\oplus2^{\lfloor \log_2 U\rfloor}\oplus 2^{\lfloor \log_2 U\rfloor-1}$，这样，我们就消掉了它二进制下的最高位。

  然后我们对 $g$ 函数进行推导。

  若 $k$ 为奇数，则有 $g(k)\oplus g(2k)=(k\oplus \varphi(k))\oplus(2k\oplus \varphi(2k))=k\oplus 2k \oplus (\varphi(k)\oplus \varphi(2k))=k\oplus 2k$；若 $k$ 为奇素数，则 $g(k)=k\oplus\varphi(k)=k\oplus(k-1)=1$。

  回到原题：

  令 $V$ 二进制中 $1$ 的数量为 $c$。
  - $c$ 为偶数：

     我们先去解 $u\oplus 2u=V$ 的解。

     显然，如果 $u\oplus 2u=V$，而 $u$ 需要用 $V$ 来表示，那么 $u$ 和 $2u$ 一定是很多项异或而来，在异或时相互配对抵消。

     记 $l=\lfloor\log_2 V\rfloor+1$（$V$ 的二进制位数），$a_i=\lfloor\frac{V}{2^i}\rfloor(0\le i \le l)$，我们能很容易地求出来 $\displaystyle u=\bigoplus_{i=1}^{l} a_i$，此时 $2u$ 相当于把 $u$ 向左移一位，$\displaystyle 2u=2\times\bigoplus_{i=1}^{l} a_i=\bigoplus_{i=1}^{l}2a_i$。
     
     若 $V\bmod 2^i<2^{i-1}$，则 $2a_i=a_{i-1}$，否则，$2a_i=a_{i-1}-1=a_{i-1}\oplus 1$。在后文中，我们认为二进制最低位为第 $1$ 位，所以，$\displaystyle 2u=\bigoplus_{i=1}^{l}2a_i=\bigoplus_{i=1}^{l}(a_{i-1}\oplus [V\bmod2^i\ge2^{i-1}])=\left(\bigoplus_{i=0}^{l-1}a_i\right)\oplus(c\text{ 个 }1)$，因为 $c$ 是偶数，所以 $\displaystyle 2u=\bigoplus_{i=0}^{l-1}a_i=\left(\bigoplus_{i=1}^{l-1}a_i\right)\oplus V$，所以 $u\oplus 2u=V\oplus a_l$，因为 $2^l>V$，所以 $a_l=0$，所以 $u\oplus 2u=V$，得证。

     然后我们还需要继续对 $u$ 分讨：

     - $u=0$，显然无需操作，也不应操作。
     - $u$ 是奇数，此时 $g(u)\oplus g(2u)=u\oplus 2u$ 自然满足，所以此时操作 $u$ 和 $2u$ 即可。
     - $u$ 是偶数，且不为 $0$：
       
       令 $q=u\oplus 1$，所以 $u=q\oplus 1$，所以 $u\oplus 2u=q\oplus 1\oplus 2(q\oplus 1)=1\oplus q \oplus 2q \oplus 2=(1\oplus 2)\oplus(q\oplus 2q)=g(2)\oplus (q\oplus 2q)$，我们发现，$u$ 是偶数，所以 $q$ 是奇数，所以 $g(q)\oplus g(2q)=q\oplus 2q$，所以 $V=g(2)\oplus g(q)\oplus g(2q)$，所以，我们操作 $2,q,2q$，因为 $u$ 的二进制在最低位上是 $0$，所以异或 $1$ 后，最低位会被翻转，所以 $q=u+1$，又因为 $u\ge 2$，所以 $q\ge 3$，所以不会重复。
  - $c$ 为奇数：

    考虑把 $c$ 变为偶数，所以我们可以找一个小的素奇数，先把 $V$ 二进制最后一位反转掉（素奇数的 $g$ 值是 $1$），$c$ 变为偶数，按照上面的去求答案序列即可，最后再把 $3$ 或 $5$ 或 $7$（素奇数）中任意一个没有在答案序列中出现过的放进去即可。
  
  加操作序列的时候记得不要把 $1$ 加进去！虽然 $g(1)=1\oplus 1=0$ 不会影响答案，但是题面里不让操作 $1$，所以不要加进去。
 
  操作序列中任意一个数不会超过 $n$ 的证明：由 $0\le V < x$，对任意 $i\ge 1$，都有 $0\le\left\lfloor\frac{V}{2^i}\right\rfloor<\frac{x}{2}$。由于 $\frac{x}{2}$ 是 $2$ 的幂，这些数异或后仍然小于 $\frac{x}{2}$，故 $u<\frac{x}{2}$。当 $u$ 为非零偶数时，$q=u+1\le\frac{x}{2}$，又因 $x=2^{\lfloor\log_2 U\rfloor}\le n$，所以 $2u<x\le n$，$2q\le x \le n$，所以 $u,q$ 及其两倍均不超过 $n$。
    ::::

操作次数最多是 $5$，可以通过本题。

单次询问时间复杂度 $O(\log n)$。
# 代码
```cpp
//不改代码里的变量名（与上文不一样）了，自行对照式子理解 qwq。
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define int long long
ll n;
signed main(){
	cin.tie(0);
	ios::sync_with_stdio(false);
	int T;
	cin>>T;
	while(T--){
		cin>>n;
		if(n==1) cout<<"-1\n";
		else{
			if(n%4==3) cout<<"0\n";
			else if(n%4==1) cout<<"1\n3\n";
			else{
				if(n==2) cout<<"1\n2\n";
				else if(n==4) cout<<"3\n4 2 3\n";
				else if(n==6) cout<<"2\n4 3\n";
				else{
                    n=n+((n&3)==2);
					int p=(1ll<<(__lg(n)));
					n^=p^(p>>1ll);
					bool c=__builtin_popcountll(n)&1;
					int v=0;
					for(int i=1; i<=45; i++) v^=(n>>i);
					multiset<int> ans;//啥都可以，我只是为了用 count() 函数。
					ans.insert(p);
					if(v&1ll){
						if(v>1ll) ans.insert(v);
						ans.insert(2*v);
					}
					else if((!(v&1ll))&&v!=0){
						ans.insert(2);
						if((v^1ll)>1) ans.insert(v^1ll);
						ans.insert(2*(v^1ll));
					}
					if(c){
						if(!ans.count(3)) ans.insert(3);
						else if(!ans.count(5)) ans.insert(5);
						else ans.insert(7);
					}
					cout<<ans.size()<<"\n";
					while(!ans.empty()){
						cout<<(*ans.begin())<<' ';
						ans.erase(ans.begin());
					}
					cout<<'\n';
				}
			}
		}
	}
	return 0;
}
```
