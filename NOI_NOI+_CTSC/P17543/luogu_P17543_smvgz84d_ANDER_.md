发现 $w_1$ 必选，$w_{2n}$ 必不选。所以我们把中间的单独取出讨论，观察到选择方案合法，当且仅当对于中间序列任意长度为 $k$ 的前缀，选择的个数不小于 $\lfloor\frac{k}{2}\rfloor$。发现 $2 \nmid k$ 的情况可被规约到 $2\mid k$ 的情况，所以只需考虑偶数前缀就行了。可以得到一个贪心算法：

- 每次把两个数放到大根堆里，取堆顶计入答案。最后把答案加上 $w_1$。

接下来考虑带修，我们先考虑 $t = 1,3$ 的情况，因为不会改变奇偶性。可以开大根堆 $A$ 维护没被选的点值，小根堆 $B$ 维护已被选的点值。同时维护答案以及当前序列的第一个值 $u$ 和最后一个值 $v$。

对于 $t = 1$ 的情况，相当于在序列前面拼上 $\{y,x\}$，那么 $y$ 必选，在 $\{x,u\}$ 中决策。其中 $\max(x,u)$ 必选，剩下的那个数字也有可能在后面的决策中从堆中取出，所以剩下数字还要和 $B$ 的堆顶比较，取较优的。

对于 $t = 3$ 的情况，同理在 $\{v,x\}$ 中决策，直接模拟即可。

对于 $t = 2$ 的情况，可以把上述操作封装，分别用 $X,Y$ 维护当前序列和去除首尾后的序列的答案。这样操作时，直接令 $Y \gets X'$，而 $X$ 可以在 $Y'$ 的基础上加四个数维护，各用一次 $t = 1,2$ 的操作即可。

时间复杂度线性对数。

``` cpp
struct info {
	ll ans;
	int fir, lst;
	priority_queue<int> A;
	priority_queue<int, vector<int>, greater<int>> B;
	void clr() {
		ans = 0, fir = lst = -2e9;
		while(!A.empty()) A.pop();
		while(!B.empty()) B.pop();
		return;
	}
	void front(int x, int y) {
		if(fir == -2e9) {
			fir = ans = y, lst = x;
			return;
		}
		ans -= fir, ans += y;
		swap(y, fir);
		if(x > y) swap(x, y);
		if(B.empty()) {
			ans += y;
			A.push(x), B.push(y);
			return;
		}
		int mn = B.top();
		ans -= mn, B.pop();
		if(mn < x) ans += x + y, B.push(x), B.push(y), A.push(mn);
		else ans += mn + y, B.push(mn), B.push(y), A.push(x);
		return;
	}
	void back(int x, int y) {
		if(fir == -2e9) {
			fir = ans = x, lst = y;
			return;
		}
		swap(lst, y);
		A.push(x), A.push(y);
		int mx = A.top();
		A.pop();
		ans += mx, B.push(mx);
		return;
	}
} X, Y;

int q;

void TEST() {
	cin>>q;
	deque<int> dq;
	X.clr(), Y.clr();
	while(q --) {
		int op, x, y;
		cin>>op>>x>>y;
		if(op == 1) {
			if(dq.empty()) X.front(x, y);
			else X.front(x, y), Y.front(dq.front(), x);
			dq.push_front(x), dq.push_front(y);	
		} else if(op == 3) {
			if(dq.empty()) X.back(x, y);
			else X.back(x, y), Y.back(dq.back(), x);
			dq.push_back(x), dq.push_back(y);
		} else if(op == 2) {
			if(dq.empty()) X.front(y, x);
			else swap(X, Y), X.front(dq.front(), x), X.back(dq.back(), y);
			dq.push_front(x), dq.push_back(y);
			
		}
		cout<<X.ans<<endl;
	}
	return;
}
```
