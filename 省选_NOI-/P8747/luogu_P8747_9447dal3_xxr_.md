不用线段树，不用栈，只需要我们喜闻乐见的暴力数据结构 `bitset` 和值域分块。

首先判断最后答案的形态，一定是存在某个点 $x$ 满足 $[1,x]$ 降序，而 $(x+1,n]$ 升序。
- 这里使用反证法来证明这个结论。
- 首先存在前后缀肯定分别是降序升序的，这点毋庸置疑。
- 那么假设存在一个位置 $y$ 和另一个位置 $z$ 满足 $[1,y]$ 降序，同时 $(y,z]$ 升序，同时 $(z,n]$ 升序，那么后两者不可以合并的条件就是 $A_z > A_{z+1}$ 我们只需要证明这样的情况是不存在的即可。
- 对于原序列，均满足 $A_i < A_{i+1}$ 而我们需要找到一个位置 $z$ 满足 $A_z > A_{z+1}$ 肯定需要之前进行过一次操作 `0` 且操作区间满足 $[1,z+1]\in [1,x]$ 也就是需要满足 $x > z$。那么此时我们发现区间 $(y,z]$ 并不满足升序条件，为了让它满足升序条件，我们肯定会进行操作 `1` 并且操作区间 $(y,n]\in [x,n]$ 的，也就是需要满足此时的 $x$ 是满足 $x\le y + 1$。
- 这个情况下的 `1` 操作也会使得区间 $(y,n]$ 升序，自然并不满足 $A_z > A_{z+1}$ 的情况。故假设是不成立的。

得证后该如何实现这个过程呢？

考虑维护一个上述的分界点 $y$ 对于操作，如果操作的区间是分界点已经包含了的，不用管，否则我们需要把某一部分放到分界点的另一部分。

由于我们维护的过程中，无一不是上述情况，此时均满足分界点两侧距离分界点越远值越大，反之值越小，所以我们只需要维护某一部分前 $k$ 小的部分放到另一部分就行了，可以使用值域分块加 `bitset` 优化这个过程。

代码中的 $A$ 指分界点左边的点，降序，代码中 $B$ 指的是分界点右侧的点，升序。

时间复杂度是 $O(\frac {n^2}{w})$ 的，空间是 $\frac{n}{w}$ 的。

代码：
```cpp
#include<iostream>
#include<bitset>
const int N = 1e5 + 5;
const int K = 500;
std::bitset<505> A[220],B[220];
int n,q,cnt = 1;
int main(){
	std::ios::sync_with_stdio(false);
	std::cin.tie(nullptr);
	std::cin >> n >> q;
	for(int i = 1;i <= n; ++i){
		B[i/K][i%K] = 1;
	}
	for(int i = 1;i <= q; ++i){
		int op,x,res = 0;
		std::cin >> op >> x;
		if(op){
			if(cnt <= x) continue;
			res = cnt - x;
			for(int j = 0;j <= 200 && res; ++j){
				if((int)A[j].count() <= res){
					res -= A[j].count();
					B[j] |= A[j];
					A[j].reset();
				}else{
					for(int k = 0;k < K && res; ++k){
						if(A[j][k]){
							A[j][k] = 0;
							B[j][k] = 1;
							-- res;
						}
					}
				}
			}
			cnt = x;
		}else{
			if(cnt - 1 >= x) continue;
			res = x - (cnt - 1);
			for(int j = 0;j <= 200 && res; ++j){
				if((int)B[j].count() <= res){
					A[j] |= B[j];
					res -= B[j].count();
					B[j].reset(); 
				}else{
					for(int k = 0;k < K && res; ++k){
						if(B[j][k]){
							A[j][k] = 1;
							B[j][k] = 0;
							-- res;
						}
					}
				}
			}
			cnt = x + 1;
		}
	}
	for(int i = 200; ~i ; --i){
		for(int j = K - 1; ~j ; --j){
			if(A[i][j]){
				std::cout << i * K + j <<' ';
			}
		}
	}
	for(int i = 0;i <= 200; ++i){
		for(int j = 0;j < K; ++j){
			if(B[i][j]){
				std::cout << i * K + j <<' ';
			}
		}
	}
	return 0;
}
```
