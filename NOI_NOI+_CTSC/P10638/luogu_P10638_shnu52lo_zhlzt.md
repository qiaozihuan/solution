### 题解

写这题之前建议把 [P10639 BZOJ4695 最佳女选手](https://www.luogu.com.cn/problem/P10639) 敲完。

关于吉司机线段树的介绍和应用，以及最佳女选手的分析和代码可以参见 [OI-Wiki](https://oi-wiki.org/ds/seg-beats/)。

然后这题可以直接在最佳女选手的板子上改：

- 操作 $1$ 对区间赋 $c$，相当于对区间取一遍最小值和一遍最大值，单次时间复杂度 $O(\log^2n)$。

- 操作 $2$ 对区间加 $c$ 并对 $0$ 取较大值，直接二次调用函数即可，单次时间复杂度 $O(\log^2n)$。

- 操作 $3$ 注意到始终有 $a_i\ge 0$，需要重写一下 query，单次时间复杂度 $O(\log n)$。

这里给出操作 $3$ 的代码（利用了 $a_i$ 始终非负的条件）：

```cpp
typedef int t;
int query(t l,t r,t p,t pl,t pr){
	if(tree[p].mn>0ll) return 0;
	if(l<=pl and pr<=r) return tree[p].mnc;
	int mid=(pl+pr)>>1; int ans=0; 
	pushdown(p,pl,pr);
	if(l<=mid) ans+=query(l,r,p<<1,pl,mid);
	if(r>mid) ans+=query(l,r,p<<1|1,mid+1,pr);
	return ans;
}
```

其中 $mn$ 表示最小值，$mnc$ 表示最小值出现次数。

### 代码实现

代码 4.01KB 只好放云剪贴板里了，[Link](/paste/oi8kv0i7)。
