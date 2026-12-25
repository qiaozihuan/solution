# 前言

[zhangyaiwei](https://www.luogu.com.cn/user/684245) 已经给出了复杂度 $\mathcal O(n\log n\cdot\alpha(n))$ 的做法，但是并没有人给出严格 $\mathcal O(n\log n)$ 的做法，那就让我给一个 CDQ+单调栈+懒标记的做法，保证严格比并查集好写。

# 解题思路

我的 ds 能力比较一般，所以我直接在样例上将匹配关系画出来。

![](https://cdn.luogu.com.cn/upload/image_hosting/uelr5zhn.webp)
好复杂，尝试扫描线无果。

![](https://cdn.luogu.com.cn/upload/image_hosting/uattv50d.webp)
考虑 CDQ 分治，取一条直线，假设两边内部的匹配关系已经解决了，我们着重分析穿过红线的的匹配关系。

![](https://cdn.luogu.com.cn/upload/image_hosting/t7r0vzmf.webp)

我们取左边从上往下第三个点，为什么它不能和右边最上面一个点匹配？因为左边第一个点挡住了。为什么它不能右边第三个点匹配？因为右边第二个点挡住了它。

也就是说不能匹配的情况可能有左边点的影响和右边点的影响，左边点的影响是比它靠右的点可能会覆盖一些点，而且这个点越低影响越大，我们从上往下扫描，维护一个 $x$ 坐标递减的单调栈，那么当前点的能够匹配的点的 $y$ 坐标不高于栈顶元素的 $y$ 坐标。

右边点的影响是只有从上往下 $x$ 坐标单调递增的点可能有贡献，维护一个 $x$ 坐标递增的单调栈，只有那些点有可能被匹配。那么我们只需要从上往下扫描线就可以了。

一种直接的思路是单调栈上二分出第一个合法的位置，但是复杂度就多了一个 $\log$，我们考虑在每次左边元素入栈的时候就将它能覆盖掉的元素个数 $cnt$ 找出来（不就是当前右单调栈的栈顶吗）。

发现这个东西它只会变小，不会变大，于是考虑在删除右单调栈的时候同步更新左单调栈里面的元素 $cnt$，即左单调栈里面的所有元素的 $cnt$ 都要与新右单调栈的元素个数取 $\min$。

由于左单调栈里面的 $cnt$ （从栈底到栈顶）是单调递增的，所以我们只需要更新栈顶元素的 $cnt$，每次对左单调栈删元素的时候让新栈顶 $cnt$ 和原栈顶 $cnt$ 取 $\min$ 就可以了。

# 减小常数

在右单调栈更新的时候在不能再删元素的时候更新左单调栈栈顶，不要每删一个元素都更新。

左单调栈被删除的栈顶由于不会被复用，可以直接对删除的元素的 $cnt$ 取 $\min$，只更新最终的左单调栈栈顶。

但是为什么还是没有最优解呢……

:::info[Code]
```cpp
inline ll cdq(int l, int r) {
	if(l == r) return 0;
	int mid = (l + r) >> 1;
	ll res = 0;
	res += cdq(l, mid), res += cdq(mid + 1, r);
	int curl = l, curr = mid + 1, totcnt = l;
	top1 = top2 = 0;
	while(curl <= mid && curr <= r) {
		int mn = 1000000000;
		if(a[p[curl]][1] > a[p[curr]][1]) {
			while(top1 && a[stk1[top1]][0] <= a[p[curl]][0]) mn = min(mn, curlim[top1--]);
			curlim[top1] = min(curlim[top1], mn);
			res += top2 - curlim[top1];
			stk1[++top1] = p[curl];
			curlim[top1] = top2;
			tmp[totcnt++] = p[curl++];
		}
		else {
			while(top2 && a[stk2[top2]][0] >= a[p[curr]][0]) --top2;
			curlim[top1] = min(curlim[top1], top2);
			stk2[++top2] = p[curr];
			tmp[totcnt++] = p[curr++];
		}
	}
	while(curr <= r) tmp[totcnt++] = p[curr++];
	while(curl <= mid) {
		int mn = 1000000000;
		while(top1 && a[stk1[top1]][0] <= a[p[curl]][0]) mn = min(mn, curlim[top1--]);
		curlim[top1] = min(curlim[top1], mn);
		res += top2 - curlim[top1];
		stk1[++top1] = p[curl];
		curlim[top1] = top2;
		tmp[totcnt++] = p[curl++];
	}
	for(int i = l; i <= r; ++i) p[i] = tmp[i];
	return res;
}
void work(){
	read(n);
	for(int i = 1; i <= n; ++i) read(a[i][0], a[i][1]), p[i] = i;
	sort(p + 1, p + 1 + n, [&](int x, int y) {
		return a[x][0] < a[y][0];
	});
	write(cdq(1, n));
	return ;
}
```
:::
