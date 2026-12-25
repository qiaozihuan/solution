没去考 APIO，赛后看这题是签到，遂做。

---

这题的 sub1 到 sub4 貌似都有不同的解法。我做了 sub2 到 sub4，把 sub4 的代码略微改了一下就能过 sub1。

下文称被插入的数字为 $V$，我们构造的数组为 $a$，插入 $V$ 后的数组为 $a'$。

# subtask 2

注意到 $V$ 只有 $3$ 不同的取值。初始数组 $a = \{1,2,3\}$，然后我们来分讨下面 $3$ 种情况。

* $V = 1$，$a' = \{1,{\color{Red}1},2,3\}$，可以发现 $a'_0 + a'_3 = 4,a'_1 + a'_2 = 3,a'_0 + a'_3 {\color{Red}>} a'_1 + a'_2$。
* $V = 2$，$a' = \{1,2,{\color{Red}2},3\}$，可以发现 $a'_0 + a'_3 = 4,a'_1 + a'_2 = 4,a'_0 + a'_3 {\color{Red}=} a'_1 + a'_2$。
* $V = 3$，$a' = \{1,2,3,{\color{Red}3}\}$，可以发现 $a'_0 + a'_3 = 4,a'_1 + a'_2 = 5,a'_0 + a'_3 {\color{Red}<} a'_1 + a'_2$。

因此只需要比较 $a'_0 + a'_3 $ 与 $a'_1 + a'_2$ 之间的大小关系即可。

::::info[subtask2 的代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
int compare_tastiness(vector<int> S1, vector<int> S2);

vector<int> bake_cakes(int N,int W,int K){
	vector<int> ans;
	ans.resize(3);ans[0] = 1,ans[1] = 2,ans[2] = 3;
	return ans;
}

int find_tastiness(int m,int W,int K){
	vector<int> s1,s2;s1.resize(2),s2.resize(2);
	s1[0] = 0,s1[1] = 3,s2[0] = 1,s2[1] = 2;
	int num = compare_tastiness(s1,s2);
	if(num == 1)return 1;
	else if(num == 0)return 2;
	return 3;
}
```
::::

# subtask3

$W = 10^9,N = 40,K = 30$，这个数据范围看着就和二进制有很大的关系。

考虑 $a = \{2^0,2^1,\cdots,2^{29}\}$ 一共 $30$ 个数字，考虑先找到 $V$ 的位置下标，称为阶段 1，然后求出 $V$ 的值，称为阶段 2。

阶段 1 中，称对 $x$ 操作为钦定 $x$，比较 $\sum_{i=0}^{x-1} a'_i$ 和 $a'_x$ 的大小，前者放入 $S_1$，后者放入 $S_2$。尝试从 $29$ 开始大往小操作，对数字 $x$ 操作后的结果做分讨：

* 结果为 $1$，则可以证明当前 $x$ 是 $V$ 或 $V$ 的位置在 $x$ 的前面。
* 结果为 $-1$，则位置 $x+1$ 一定为 $V$ 的位置，且操作 $x+1$ 的结果一定是 $1$。
* 结果为 $0$ 此时需要操作 $x-1$，并再进行 $2$ 类分讨论：
> * 新操作结果为 $-1$，则位置 $x$ 为 $V$，且 $V = 2^x - 1$
> * 新操作结果为 $0$，则 $V = 1$ 且 $V$ 一定在下标为 $0$ 的位置。
> * 新操作结果为 $1$ 不合法，不需要考虑。

找到 $V$ 的位置后进入阶段 2，按照每个 bit 位置确定 $V$ 的值域，可以发现 $V$ 一定有 $2^{x-1}$ 这个 bit。只需要遍历后方的 $0 \sim x-2$ 这些 bit 就行了。最多操作次数为 $30$ 次。

::::info[subtask3 的代码]
```cpp
#include<bits/stdc++.h>
//#include"cake.h"
#define ll long long
using namespace std;
int compare_tastiness(vector<int> S1, vector<int> S2);

vector<int> bake_cakes(int N,int W,int K){
	vector<int> ans;
	ans.resize(30);
	for(int i = 0;i < 30;++i)ans[i] = (1<<i);
	return ans;
}

int find_tastiness(int m,int W,int K){
	// 先尝试找到 V 的位置
	int pos = 0;
	// 目前一共有 0~30 一共 31 个位置，V = 1 会判掉，因此 V 的位置必定在 1~30
	vector<int> s1,s2;s2.resize(1),s1.resize(29);
	for(int i = 0;i < 29;++i)s1[i] = i;
	for(int i = 29;i >= 1;--i){
		s2[0] = i;
		int s = compare_tastiness(s1,s2);
		if(s == 1){// 正常现象， 
			
		}else if(s == 0){// 可以确定 V 值的情况 
			s1.pop_back();s2[0] = i-1;
			int t = compare_tastiness(s1,s2);
			if(t == -1)return (1<<i) - 1;
			else return 1;
		}else{
			pos = i + 1;break;// 是上一个 
		}
		s1.pop_back();// 扔掉最后一个 
	}
	s2[0] = pos;// 第 pos 个就是 v 的位置
	s1.clear();
	s1.push_back(pos-1);// v 一定有 pos-1 这个位置
	int ans = (1<<pos-1);pos -= 2;
	while(pos >= 0){
		s1.push_back(pos);
		int num = compare_tastiness(s1,s2);
		if(num == 1)s1.pop_back();
		else{
			ans += (1<<pos);
			if(num == 0)return ans;
		}
		--pos;
	}
	return ans;
}
```
::::

# subtask4

~~一个非常揪心的 subtask~~。

注意到 $\sqrt[7]{2000} \approx 2.961936 \approx 3$，这就意味着每次操作至少要使得约 $\frac{2}{3}$ 的数字被排除。

原问题可以转化成存在数组 $b$ 长为 $2001$ 下标从 $1$ 开始，原满足 $b_i = i$，现在选择了一个位置 $p$ 使得 $b_p,b_{p+1},\cdots b_{2001}$ 均减去了 $1$，要找到这个位置 $p$。找到位置 $p$ 之后可以发现 $V = p - 1$。我们的操作为每次可以钦定 $2$ 个位置 $x,y$ 和一个常数 $c$，将 $b_x + b_y$ 与 $x+y + c$ 作比较。我们发现只需要将 $1\sim 1999$，足够多的数字 $2000$，$2000 + 1,2000 + 2 \cdots,2000 + 128$，和足够多的 $2200$ 放入数组 $a$ 即可在不受 $V$ 值域影响的情况下稳定实现如上的操作。

假设当前已经确定位置 $p$ 的值域为 $[l,r]$，定义 $len = r-l+1,l' = l + \lfloor\frac{l}{3}\rfloor,r' = r - \lfloor\frac{r}{3}\rfloor$，假定 $l' \le r'$，尝试判断 $p$ 与 $l',r'$ 之间的关系。可以尝试比较 $b_{l'-1} + b_{r'}$ 与 $l'+r'-2$ 之间的关系，做下列分讨：

* $b_{l'-1} + b_{r'} > l'+r'-2$，则证明开始出现 $-1$ 的位置在 $r'$ 右侧。
* $b_{l'-1} + b_{r'}= l'+r'-2$，则 $b_{r'}$ 被减去了 $1$，$b_{l'-1}$ 没有，因此 $p$ 在 $l'$ 到 $r'$ 中间。
* $b_{l'-1} + b_{r'} < l'+r'-2$，则 $b_{l'-1}$ 与 $b_{r'}$ 均被减 $1$，$p$ 在 $l'$ 左侧。

我们通过一次操作成功抛弃了约 $\frac{2}{3}$ 的区间。注意如果实际按照类似的实现方法，可能会导致操作次数达到 $8$ 次，或者 $l',r'$ 不符合预期要求，无法通过 sub4，因此需要一些更加精细化的实现，例如调整 $len$ 的值，调整 $l',r'$ 的值等。

::::info[subtask4 的代码]
```cpp
#include<bits/stdc++.h>
// #include"cake.h"
#define ll long long
using namespace std;
int compare_tastiness(vector<int> S1, vector<int> S2);
vector<int> s1,s2;
int base[1010];
vector<int> bake_cakes(int N,int W,int K){
	// 提前构造 1~2000，后面会放置很多，0 号位置要放一个 1 占位
	vector<int> ans;
	int pos = 0;ans.emplace_back(1);
	for(int i = 1;i <= 2000;++i){
		ans.emplace_back(i);
	}
	pos = 2002;// pos 位置未被占用
	base[0] = pos;
	for(int i = 1;i <= 100;++i)ans.emplace_back(2000),++pos;
	for(int i = 1;i <= 200;i <<= 1)base[i] = pos,ans.emplace_back(2000+i),++pos;
	base[200] = pos;for(int i = 1;i <= 100;++i)ans.emplace_back(2200),++pos;
	return ans;
}

void make_gap(int x){// 使得 s2 比 s1 多 x
	int ptr2 = base[200],ptr1 = base[0];
	while(x >= 200){
		x -= 200;s2.emplace_back(ptr2++),s1.emplace_back(ptr1++);
	}
	for(int i = 128;i >= 1;i >>= 1){
		if(x < i)continue;
		s2.emplace_back(base[i]),s1.emplace_back(ptr1++);
		x ^= i;
	}
}

int find_tastiness(int m,int W,int K){
	int l = 2,r = 2001;
	int len = 729;
	while(l < r){
		int lq = len + l,rq = r - len;
		if(lq > rq)lq = rq;
		s1.clear(),s2.clear();
		s1.emplace_back(lq-1),s1.emplace_back(rq);// 预期大小是 lq+rq-2
		make_gap(lq+rq-2);
//		for(int &x:s1)printf("[%d]",x);printf("\n");
//		for(int &x:s2)printf("[%d]",x);printf("\n----------------------\n");

		int t = compare_tastiness(s1,s2);
//		printf("l = %d r = %d [%d,%d] t = %d\n",l,r,lq,rq,t);
		if(t == 0)l = lq,r = rq;
		else if(t == 1)l = rq + 1;
		else r = lq - 1;
		len /= 3;
	}
	return l-1;
}
```
::::

# 写在最后

APIO 有自动拼包，但是赛后补题要写数据分治。~~洛谷什么时候可以支持非比赛题自动拼包~~。

::::info[带数据分治的完整通过代码]
```cpp
#include<bits/stdc++.h>
//#include"cake.h"
#define ll long long
using namespace std;
int compare_tastiness(vector<int> S1, vector<int> S2);
vector<int> s1,s2;
int base[1010],state;
vector<int> bake_cakes(int N,int W,int K){
	if(W == 100 || W == 2000)state = 1;
	else if(W == 3)state = 2;
	else state = 3;
	vector<int> ans;
	if(state == 1){
		// 提前构造 1~2000，后面会放置很多，0 号位置要放一个 1 占位
		int pos = 0;ans.emplace_back(1);
		for(int i = 1;i <= W;++i){
			ans.emplace_back(i);
		}
		pos = W + 2;// pos 位置未被占用
		base[0] = pos;
		for(int i = 1;i <= 100;++i)ans.emplace_back(W),++pos;
		for(int i = 1;i <= 200;i <<= 1)base[i] = pos,ans.emplace_back(W+i),++pos;
		base[200] = pos;for(int i = 1;i <= 100;++i)ans.emplace_back(W+200),++pos;
	}else if(state == 2){
		ans.resize(3);ans[0] = 1,ans[1] = 2,ans[2] = 3;
	}else{
		ans.resize(30);
		for(int i = 0;i < 30;++i)ans[i] = (1<<i);
	}
	return ans;
}

void make_gap(int x){// 使得 s2 比 s1 多 x
	int ptr2 = base[200],ptr1 = base[0];
	while(x >= 200){
		x -= 200;s2.emplace_back(ptr2++),s1.emplace_back(ptr1++);
	}
	for(int i = 128;i >= 1;i >>= 1){
		if(x < i)continue;
		s2.emplace_back(base[i]),s1.emplace_back(ptr1++);
		x ^= i;
	}
}

int find_tastiness(int m,int W,int K){
	if(state == 1){
		int l = 2,r = W+1,len;
		if(W == 2000)len = 729;
		else len = 81;
		while(l < r){
			int lq = len + l,rq = r - len;
			if(lq > rq){
				if(rq >= l && rq <= r)lq = rq;
				else if(lq >= l && lq <= r)rq = lq;
				else lq = rq = l;
			}
			s1.clear(),s2.clear();
			s1.emplace_back(lq-1),s1.emplace_back(rq);// 预期大小是 lq+rq-2
			make_gap(lq+rq-2);
			
			int t = compare_tastiness(s1,s2);
//			printf("[%d,%d] {%d,%d} t = %d\n",l,r,lq,rq,t);
			if(t == 0)l = lq,r = rq;
			else if(t == 1)l = rq + 1;
			else r = lq - 1;
			len /= 3;
		}
		return l-1;	
	}else if(state == 2){
		s1.resize(2),s2.resize(2);
		s1[0] = 0,s1[1] = 3,s2[0] = 1,s2[1] = 2;
		int num = compare_tastiness(s1,s2);
		if(num == 1)return 1;
		else if(num == 0)return 2;
		return 3;
	}else{
		// 先尝试找到 V 的位置
		int pos = 0;
		// 目前一共有 0~30 一共 31 个位置，V = 1 会判掉，因此 V 的位置必定在 1~30
		s2.resize(1),s1.resize(29);
		for(int i = 0;i < 29;++i)s1[i] = i;
		for(int i = 29;i >= 1;--i){
			s2[0] = i;
			int s = compare_tastiness(s1,s2);
			if(s == 1){// 正常现象， 
				
			}else if(s == 0){// 可以确定 V 值的情况 
				s1.pop_back();s2[0] = i-1;
				int t = compare_tastiness(s1,s2);
				if(t == -1)return (1<<i) - 1;
				else return 1;
			}else{
				pos = i + 1;break;// 是上一个 
			}
			s1.pop_back();// 扔掉最后一个 
		}
		s2[0] = pos;// 第 pos 个就是 v 的位置
		s1.clear();
		s1.push_back(pos-1);// v 一定有 pos-1 这个位置
		int ans = (1<<pos-1);pos -= 2;
		while(pos >= 0){
			s1.push_back(pos);
			int num = compare_tastiness(s1,s2);
			if(num == 1)s1.pop_back();
			else{
				ans += (1<<pos);
				if(num == 0)return ans;
			}
			--pos;
		}
		return ans;
	}
}
::::
