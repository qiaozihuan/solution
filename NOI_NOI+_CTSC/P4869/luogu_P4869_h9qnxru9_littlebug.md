前置芝士：[线性基](https://www.luogu.com.cn/problem/P3812)。

异或问题，还要求排名，显然要用线性基做。

首先线性基查排名是容易的，因为不同子集异或出来的数一定不同，所以查 $x$ 的排名直接把 $x$ 二进制拆位，看看线性基里每一个有值的位置 $i$，在 $x$ 的第 $i$ 位是否为 $1$ 即可。

但是线性基是去重的，而这题要求的是不去重。所以就要求异或出来的每个数的出现次数。

结论：~~观察样例可以发现~~，令 $T$ 为未成功插入线性基里的数集，则每个数的出现次数均为 $2^{|T|}$。

>Proof. 令 $S$ 为成功插入线性基里的数集，$T$ 为未成功插入线性基里的数集。那么根据线性基的构造过程，显然 $T$ 中的任何一个数都可以被 $S$ 的一个子集 $S_0$ 异或出来，进而 $T$ 中的任何一个子集 $T_1$ 都可以被 $S$ 的一个子集 $S_1$ 异或出来。
>
>所以对于线性基中可以异或出来的任意一个数 $x$，对于任意 $T_1$，都可以找到对应的 $S_1$ 使得 $T_1 \oplus S_1 = 0$，所以 $x \oplus T_1 \oplus S_1 = x$。又因为两两互异的 $T_1$ 有 $2^{|T|}$ 个，所以 $x$ 出现次数的下界就是  $2^{|T|}$。
>
>然后发现，显然不同的 $x$ 总共有 $2^{|S|}$ 个（包括 $0$），所以按照下界把所有出现次数加起来，共有 $2^{|S|} \times 2^{|T|} = 2^n$ 个，正好对应了原数集（即 $S \cup T$，即原序列）的每个子集，所以显然这也是上界。

时间复杂度 $O(n \log V)$。

```cpp
class basis
{
private:
	const static int bit=30;
	int a[bit+1],siz=0;
	
public:
	il basis(){siz=0,memset(a,0,sizeof(a));}
	il int size(){return siz;}
	
	il void ins(int x)
	{
		rpe(i,bit,0) if(x>>i&1)
		{
			if(a[i]) x^=a[i];
			else
			{
				rep(j,0,i-1) x>>j&1 && (x^=a[j]);
				rep(j,i+1,bit) a[j]>>i&1 && (a[j]^=x);
				a[i]=x,++siz; return;
			}
		}
	}
	
	il int q_rk(int x)
	{
		int ans=0,pw=1;
		rep(i,0,bit) a[i] && (x>>i&1 && (ans+=pw),pw<<=1);
		return ans;
	}
} b;

il int fpow(int a,int b) {int ans=1; for(;b;b&1&&(ans=mod_(ans*a)),b>>=1,a=mod_(a*a)); return ans;}

int n,q;

il void solve()
{
	read(n); rep(i,1,n) b.ins(read());
	
	read(q);
	write(mod_(b.q_rk(q)*fpow(2,n-b.size())+1));
}
```

---

华风夏韵，洛水天依！
