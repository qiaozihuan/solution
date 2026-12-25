# [P17615 [Math+Girl×1] Passionfruit Pantheon / Modular Inverse](https://www.luogu.com.cn/problem/P17615)
来个打表找规律题解。  
## Description
考虑如下求逆元的代码（其中 `/` 表示向下取整的整数除法，`%` 表示取模）：

```
function inv(a, m):
    if a < 2:
        return a
    return (m - m / a) * inv(m % a, m) % m
```

给定 $M$。求有多少个 $2\leq m\leq M$ 满足：
* $m$ 是合数；
* 但是对所有满足 $1\leq a<m$ 且 $\gcd(a,m)=1$ 的正整数 $a$，$\operatorname{inv}(a,m)$ 可以正确地算出 $a$ 在模 $m$ 意义下的逆元（也就是说，$a\operatorname{inv}(a,m)\equiv 1\pmod m$）。
当 $M=10$ 时，满足条件的 $m$ 为 $4,6,9,10$，因此答案为 $4$。

多测，$T \leq 10^5,M \leq 10^{14}$。
## Solution
首先合法的 $m$ 是固定的，考虑如何求出值域内合法的 $m$ 即可。

由于是数学题，不妨考虑打个表找一下规律。

把 `inv()` 记忆化一下，然后枚举 $m$。

可以参考以下代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
#define per(a,b,c) for(int a=(b);a>=(c);--a)
const int V=1e6;
bool np[V+5];
vector <int> pri;
int n;
int res[V];
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  rep(i,2,V){
    if(!np[i]) pri.push_back(i);
    for(int x:pri){
      if(x*i>V) break;
      np[i*x]=1;
      if(i%x==0) break;
    }
  }
  cin>>n;
  res[0]=0,res[1]=1;
  rep(m,2,n) if(np[m]){
    bool flg=1;
    rep(i,2,m-1) res[i]=1LL*(m-m/i)*res[m%i]%m;
    rep(i,1,m-1) if(__gcd(i,m)==1&&1LL*i*res[i]%m!=1) flg=0;
    if(flg) cout<<m<<'\n';
  }
  return 0;
}
```
输入 $1000$，我们可以得到这些数：  
`
4
6
9
10
21
25
49
55
121
169
253
289
361
529
841
961
`。

看上去有好多平方数，由于本题显然是数论题，不妨做一下质因数分解。

$4=2 \times 2$，  
$6=2 \times 3$，  
$9=3 \times 3$，  
$10=2 \times 5$，  
$21=3 \times 7$，  
$25=5 \times 5$，  
$49=7\times 7$，  
$55=5 \times 11$，  
$121=11 \times 11$，  
$169=13 \times 13$，  
$253=11 \times 23$，  
$289=17 \times 17$，  
$361=19 \times 19$，  
$529=23 \times 23$，  
$841=29 \times 29$，  
$961=31 \times 31$。

发现除了 $6$ 以外，这些数的质因数分解都是 $p^2$ 和 $pq$ 的形式，其中 $p,q$ 是质数，$q=2p+1$。

考虑多打一点表验证一下。

跑到 $50000$，一共有 `4
6
9
10
21
25
49
55
121
169
253
289
361
529
841
961
1081
1369
1681
1711
1849
2209
2809
3403
3481
3721
4489
5041
5329
5671
6241
6889
7921
9409
10201
10609
11449
11881
12769
13861
15931
16129
17161
18769
19321
22201
22801
24649
25651
26569
27889
29929
32041
32761
34453
36481
37249
38809
39601
44521
49729` 这些数，可以验证是符合规律的。  

找出这些数是简单的，由于 $V=10^{14}$，这些数都是两个质数的积，只需要筛到 $\sqrt V$ 即可。  
但是注意有 $p(2p+1)$ 这类的 $m$，所以要筛到 $\sqrt {2V}$ 多一些，实现的时候筛到了 $2 \times 10^7$。

于是可以把所有 $m$ 存起来。  

具体地，先把 $6$ 放进去，然后枚举 $[1, \sqrt V]$ 的所有质数 $p$，把 $p^2$ 放进去，如果 $2p+1$ 也是质数，把 $p(2p+1)$ 也放进去。

回答询问是简单的，把所有的 $m$ 排序，每次询问 `upper_bound()` 找一下就行。

时间复杂度 $O(\sqrt V+T \log V)$。

空间复杂度 $O(\sqrt V)$。
## Code
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define rep(a,b,c) for(int a=(b);a<=(c);++a)
const int V=2e7;
bool np[V+5];
vector <int> pri;
int cnt;
ll a[V];
int T;
ll m;
int main(){
  ios::sync_with_stdio(0);
  cin.tie(0),cout.tie(0);
  rep(i,2,V){
    if(!np[i]) pri.push_back(i);
    for(int x:pri){
      if(x*i>V) break;
      np[i*x]=1;
      if(i%x==0) break;
    }
  }
  for(int x:pri) a[++cnt]=1LL*x*x;
  a[++cnt]=6;
  for(int x:pri) if(x*2+1<=V&&!np[x*2+1]) a[++cnt]=1LL*x*(x*2+1);
  sort(a+1,a+cnt+1);
  cin>>T;
  while(T--){
    cin>>m;
    cout<<upper_bound(a+1,a+cnt+1,m)-a-1<<'\n';
  }
  return 0;
}

```
