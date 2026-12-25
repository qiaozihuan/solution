人类一败涂地。

人类巅峰时刻。

## 思路

如果做了这场 C1 来看 C2 会好想很多。

首先，考虑将所有灯反转，即调用 ```1 1 n```。然后询问有几个灯亮着，即调用 ```2 1 n```。

然后读入这次问询的结果，记为 $t$。分类讨论。

::::info[前置内容：一个坏灯的做法]

假设这个灯是亮的，而别的灯都是灭的。

考虑二分。假设我们已经确定，这个损坏的灯在 $[l,r]$ 内。找出 $mid = \lfloor \frac{l+r}{2} \rfloor$。

调用 ```2 l mid```，能得到 $[l,mid]$ 有几个亮的灯（损坏的灯）。

如果亮的灯数量是 $1$，说明坏的灯在 $[l,mid]$ 中，令 $r \gets mid$，继续递归。  
否则，说明坏的灯在 $[mid+1,r]$ 中，令 $l \gets mid + 1$，继续递归。

跑一次这个做法需要 $\lceil \log_2n \rceil=9$ 次。

::::

### 1. 当 $t=n-2$ 时 

两个损坏的灯都是灭的。

考虑延续前面的思路——二分。

假设我们已经确定，两个损坏的灯都在 $[l,r]$ 内。找出 $mid = \lfloor \frac{l+r}{2} \rfloor$。

调用 ```2 l mid```，能得到 $[l,mid]$ 有几个灭的灯（损坏的灯）。

如果灭的灯数量是 $2$，那么令 $r \gets mid$，继续递归。  
如果灭的灯数量是 $0$，那么令 $l \gets mid+1$，继续递归。  
如果灭的灯数量是 $1$，那么 $[l,mid]$、$[mid+1,r]$ 各有一个损坏的灯。跑两次一个坏灯的做法即可。

这一个部分的次数最大为 $2+2\lceil \log_2n\rceil=20$。

### 2. 当 $t=n-1$ 时

不妨用一个坏灯的做法先把这个灭的位置求出来，记为 $pos$。这就是第一个损坏的灯。

然后考虑调用 ```1 1 n``` 反转整个序列。那么另一个损坏的灯此时一定是亮的。

这里考虑延用 $t=n-2$ 的思路，继续二分。但是我们发现了一个问题。

> **我们不知道 $pos$ 位置的灯现在有没有亮**。

事实上这不影响我们求出另一个位置。具体实现如下：

假设我们已经确定，不位于 $pos$ 的损坏的灯在 $[l,r]$ 内。找出 $mid = \lfloor \frac{l+r}{2} \rfloor$。

由于我们不知道 $pos$ 现在是否亮着，所以不能查询包含 $pos$ 的区间。

但是，$[l,mid]$ 和 $[mid+1,r]$ 至多只有一个区间包含 $pos$。所以，我们查询另一个区间。

如果查询的区间恰有一个亮的灯，直接用一个坏灯的做法即可。否则递归另一边。

这一个部分的次数最大为 $3+2\lceil \log_2n\rceil=21$。


### 3. 当 $t=n$ 时

所有灯都是亮的。

因为一个损坏的灯不会连续反转两次，调用 ```1 1 n```，此时有且仅有两个损坏的灯是亮的。

参考 $t=n-2$ 的情况，把这两个灯找出来即可。

这一个部分的次数最大为 $3+2\lceil \log_2n\rceil=21$。

---


## 代码

这写了 2KB 也是神人了。

点个赞呗qwq。

::::success[Code]
```cpp
#include<bits/stdc++.h>
using namespace std;
int n,ans[3],num;
void solve1A(int l,int r){ // 1 个黑 
	while(l < r){
		int mid = (l + r) / 2;
		cout<<2<<" "<<l<<" "<<mid<<endl;
		int val;
		cin>>val;
		if(mid - l + 1 - val == 1) r = mid;
		else l = mid + 1;
	}
	ans[++num] = l;
}
void solve1B(int l,int r){ // 1 个亮 
	while(l < r){
		int mid = (l + r) / 2;
		cout<<2<<" "<<l<<" "<<mid<<endl;
		int val;
		cin>>val;
		if(val == 1) r = mid;
		else l = mid + 1;
	}
	ans[++num] = l; 
}
void solve2A(int l,int r){ // 2 个黑 
	while(l < r){
		int mid = (l + r) / 2;
		cout<<2<<" "<<l<<" "<<mid<<endl;
		int val;
		cin>>val;
		if(mid - l + 1 - val == 2) r = mid;
		if(mid - l + 1 - val == 0) l = mid + 1;
		if(mid - l + 1 - val == 1){
			solve1A(l,mid);
			solve1A(mid + 1,r);
			break;
		}
	}
}
void solve2B(int l,int r){ // 2 个亮 
	while(l < r){
		int mid = (l + r) / 2;
		cout<<2<<" "<<l<<" "<<mid<<endl;
		int val;
		cin>>val;
		if(val == 2) r = mid;
		if(val == 0) l = mid + 1;
		if(val == 1){
			solve1B(l,mid);
			solve1B(mid + 1,r);
			break;
		}
	}
}
void solve(int l,int r){ // 1 or 2 个亮，1 个位置已知 
	while(l < r){
		int mid = (l + r) / 2;
		if(l <= ans[1] && ans[1] <= mid){
			cout<<2<<" "<<mid + 1<<" "<<r<<endl;
			int val;
			cin>>val;
			if(val == 1){
				solve1B(mid + 1,r);
				break;
			}else{
				r = mid;
			}
		}else{
			cout<<2<<" "<<l<<" "<<mid<<endl;
			int val;
			cin>>val;
			if(val == 1){
				solve1B(l,mid);
				break;
			}else{
				l = mid + 1;
			}
		}
	}
}
signed main(){
	cin.tie(0); cout.tie(0);
	ios::sync_with_stdio(0);
	int T;
	cin>>T;
	while(T--){
		num = 0;
		cin>>n;
		cout<<1<<" "<<1<<" "<<n<<endl;
		cout<<2<<" "<<1<<" "<<n<<endl;
		int tmp;
		cin>>tmp;
		if(tmp == n - 2){
			solve2A(1,n);
		}
		if(tmp == n){
			cout<<1<<" "<<1<<" "<<n<<endl;
			solve2B(1,n);
		}
		if(tmp == n - 1){
			solve1A(1,n);
			cout<<1<<" "<<1<<" "<<n<<endl;
			solve(1,n);
		}
		cout<<3<<" "<<ans[1]<<" "<<ans[2]<<endl;
	}
}
```
::::
