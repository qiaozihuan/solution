### 题意

给定整数 $A,B$，需要通过 $5000$ 次以内的操作使得 $A=B$。

操作有如下四种：$A \leftarrow 2A$、$A \leftarrow A+B$、$B\leftarrow B+A$、$B \leftarrow 2B$。

$1 \le A,B \le 10^{18}$。

### 分析

考虑 $A,B$ 想要相等，必有二者的奇偶性相同。

考虑如果只有 $A$ 是奇数，可以做自加变为偶数。其实这个过程等价于 $B \leftarrow\frac{B}{2}$。

如果自加能等价于除法，那么我们可以发现，经过不多的操作，就能把值域缩小。

先给出操作流程：

- 只要某个数是偶数，对他做除以 $2$。

- 到两个数都是奇数的时候，就小的加到大的上。

感性理解这样操作的正确性：首先值域缩小了，而且每次是减半，操作数是 $\log$ 级别的。即使后面有加回，次数依旧不会过多。而作除可以看成是去掉二进制最后一位 $0$，而每次作加必然是二奇数，加起来必然再出 $0$。看起来有点像更相减损术，感性理解操作次数差不多，大概 $O(\log^2n)$。

理性证明，可以手玩一下最坏情况：$A=2^p+1,B=2^{p-1}+1$，因为其他情况下 $A,B$ 大小关系互换发生的时间必然没有这个慢。发现经过约 $2p$ 轮，$A,B$ 大小关系会互换，然后 $p \leftarrow p-1$。

总轮数最多 $\sum_{p=0}^{60} 2p=3660$。即使算上一开始 $A,B$ 要操作变成奇数，也不会超 $5000$。

### 代码

```cpp
#include <bits/stdc++.h>
#define rep(i,a,b) for(int i=(a);i<=(b);i++)
#define per(i,a,b) for(int i=(a);i>=(b);i--)
#define int long long
using namespace std;

int a,b; 
int op[5010],n;

signed main(){
	ios::sync_with_stdio();cin.tie(0);cout.tie(0);
	cin>>a>>b;
	while(a!=b){
		while(a%2==0) a/=2,op[++n]=2;
		while(b%2==0) b/=2,op[++n]=1;
		if(a<b) b+=a,op[++n]=4;
		else if(a>b)a+=b,op[++n]=3;
	}
	cout<<n<<endl;
	rep(i,1,n){
		if(op[i]==1) cout<<"A+=A\n";
		else if(op[i]==2) cout<<"B+=B\n";
		else if(op[i]==3) cout<<"A+=B\n";
		else cout<<"B+=A\n";
	}
	return 0; 
} 
```
