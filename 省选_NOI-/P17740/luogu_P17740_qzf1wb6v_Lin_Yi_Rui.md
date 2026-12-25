::::info[迹]
对于一条途径 $w$，若边 $e_1, e_2, \ldots, e_k$ 两两互不相同，则称 $w$ 是一条迹。
::::

## 思考
直接构造显然是困难的，考虑可不可以由较小的构造进行扩展。

## 分析
假设当前需要构造大小为 $n$ 的完全图，且小于 $n$ 的图已经构造好了。

### 加入一个点
即由 $n-1$ 的图扩展为 $n$ 的图。

既然是“扩展”，那当然不能破坏原有的结构。      
因此能操作的边只有：新加入的点 $u$ 与剩余 $n-1$ 个点的连边。

![](https://cdn.luogu.com.cn/upload/image_hosting/hy7wnywj.webp)

原 $n-1$ 的图中，已经完成了对长度为 $i(1\leq i \leq n-2)$ 的迹的分配。现在只需要在可操作边中找到长度为 $n-1$ 的迹即可。      
显然，这是无解的。

### 加入两个点
即由 $n-2$ 的图扩展为 $n$ 的图。

现在可操作的边有：新加入的两个点 $u,v$ 和另 $n-2$ 点的连边，以及 $(u,v)$ 的连边。       
要求用这些边构造出长度为 $n-2$ 和 $n-1$ 的迹。

我们经过一些尝试后，就找到了一种构造方案。

## 做法
用 $2n-3$ 条可操作边，构造长度为 $n-2$ 和 $n-1$ 的迹。
### $n$ 为奇数时
![](https://cdn.luogu.com.cn/upload/image_hosting/golvhw9v.webp)
![](https://cdn.luogu.com.cn/upload/image_hosting/hzlo52uk.webp)

### $n$ 为偶数时
![](https://cdn.luogu.com.cn/upload/image_hosting/twtmmxn6.webp)
![](https://cdn.luogu.com.cn/upload/image_hosting/7lup3tiz.webp)

### 刻画
长度 $n-1$ 的迹，首先会包含边 $u\to v$。       
之后都由 $u$ 或 $v$ 出发顺序连接。对于前 $n-2$ 个点，出边和入边各一条连向 $u,v$。而具体连向哪一个，是根据连接顺序，两者交替的。

### Code
```cpp
#include<iostream>
using namespace std;
int n;

void solve1() {
	cout << "1 2\n";
	for(int i = 4; i <= n; i+=2) {
		for(int j = 1; j <= (i-2)/2; ++j) {
			if(j&1) cout << i-1 << " " << j << " ";
			else cout << i << " " << j << " ";
		}
		if(((i-2)/2)&1) cout << i << "\n";
		else cout << i-1 << "\n";
		
		cout << i-1 << " ";
		for(int j = i-2; j > (i-2)/2; --j) {
			if(j&1) cout << i-1 << " " << j << " ";
			else cout << i << " " << j << " ";
		}
		if(((i-2)/2)&1) cout << i-1 << "\n";
		else cout << i << "\n";
	}
}
void solve2() {
	cout << "1 2\n";
	cout << "2 3 1\n";
	for(int i = 5; i <= n; i+=2) {
		for(int j = 1; j <= (i-1)/2; ++j) {
			if(j&1) cout << i-1 << " " << j << " ";
			else cout << i << " " << j << " "; 
		}
		cout << "\n";
		cout << i-1 << " ";
		for(int j = i-2; j >= (i-1)/2; --j) {
			if(j&1) cout << i << " " << j << " ";
			else cout << i-1 << " " << j << " "; 
		}
		cout << "\n";
	}
}

int main() {
	cin >> n;
	if(!(n&1)) solve1();
	else solve2();
}
```
