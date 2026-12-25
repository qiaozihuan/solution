# [P7315 [COCI 2018/2019 #3] Sajam](https://www.luogu.com.cn/problem/P7315)

**双倍经验：** [**P10554 [ICPC 2024 Xi'an I] Turn Off The Lights**](https://www.luogu.com.cn/problem/P10554)。

两题差别为下表：

| 差别       | P7315 [COCI 2018/2019 #3] Sajam | P10554 [ICPC 2024 Xi'an I] Turn Off The Lights |
| ---------- | ------------------------------- | ---------------------------------------------- |
| 输出方案   | 不需要                          | 需要                                           |
| $k$ 的范围 | $k \le n$                       | $k < n$                                        |

快去偷圈！

### Algorithm:

神秘观察+构造。

### Solution:

令 $a_i$ 为第 $i$ 行的**亮灯**情况，$b_i$ 为第 $i$ 行**熄灯**情况，两者互为补集。

对于这道题目，上来是没有头绪的，我们考虑从特殊情况开始思考。

##### $k=0$ 的情况:

此时**不能**单独修改特定格子，容易发现存在**合法**操作方案的条件为**每一行亮灯状况与第一行相同或恰好相反**，$O(N)$ 判断即可。

##### $k < n$ 的情况:

此时**可以**修改一些格子，**但是由于鸽巢原理，总有一行是没有被修改的**。注意到这个之后，我们只需要枚举**每一行作为没有被修改的**。设当前枚举第 $i$ 行，仿照 $k=0$ 时候的方法进行判断，将每一行与 $a_i$ 或 $b_i$ 取异或，这样可以找出来他们与第 $i$ 行**不同的位置个数**，对 $b_i$ 取异或的目的是这一行可以通过题目中的 $1$ 操作进行取反。如果不同的位数 $\le k$ 那么存在合法解。

##### $k=n$ 的情况：

如果你能想出来 $k<n$ 的情况，那这个情况就非常显然了。

此时存在两种情况，对应的处理方式如下：

1. 同上面**有一行没有修改**，判断同上。

2. 所有行都只有一个位置被修改，枚举第 $1$ 行修改的位置后，判断同上。

时间复杂度：直接暴力 $O(N^3)$，但是我们有 `bitset`！所以可以优化为 $O(\frac{N^3}{\omega})$。

### Code:

```cpp
namespace Mr_Az{
	int T=1;
	const int N=1008;
	int n,k;
	char ch;
	bitset<N> a[N],t;
	inline void solve(){
		read(n,k);
		for(rint i=1;i<=n;i++){
			for(rint j=1;j<=n;j++){
				scanf(" %c",&ch);
				a[i][j]=ch=='o';
			}
		}
		for(rint i=1;i<=n;i++) t[i]=1;
		for(rint i=1;i<=n;i++){
			int cnt=0;
			for(rint j=1;j<=n;j++){
				cnt+=min((a[i]^a[j]).count(),(a[i]^t^a[j]).count());
			}// a[i]^t 即为 ~a[i]
			if(cnt<=k){
				puts("DA");
				return ;
			}
		}
		if(n==k){
			for(rint i=1;i<=n;i++){
				a[1].flip(i);
				for(rint j=2;j<=n;j++){
					if((a[1]^a[j]).count()!=n-1&&(a[1]^t^a[j]).count()!=n-1) goto end;
				}
				puts("DA");
				return ;
				end:;
				a[1].flip(i);
			}
		}
		puts("NE");
		return ;
	}
	inline void mian(){if(!T) read(T);while(T--) solve();}
}
```
