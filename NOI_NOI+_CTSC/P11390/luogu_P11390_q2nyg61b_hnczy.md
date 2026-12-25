前两个部分分很简单这里不做赘述。

当 $k=1$ 时，可以类似的看做在每两个数之间都是一个区间，区间求并即可。

这里可以用线段树来维护。

具体代码如下：

```c++
seg.build(1, 1, n);
    for (int i = 1; i <= n; i++) {
        seg.change(1, 1, n, pre[i] + 1, i, 1);
        if (pre[i]) 
            seg.change(1, 1, n, pre[pre[i]] + 1, pre[i], -1);
        ans += seg.query(1, 1, n, 1, i).cnt;
    }
    cout << ans << endl;
```

这里的 $pre$ 指的是上一个与它相同的下标。

如果你会了 $k=1$ 的情况，那其实 $k \le4$ 的情况也迎刃而解了。

如果我们把前面的处理看做区间求并的话，那我们的这个全部的答案就是并的交。

“这并的交太难求啦！”

那我们不妨转换一下，可以使用容斥的原理把答案改成答案与每一个交组成线性关系即可。

即若是奇数个数交，则加，反之则减。

代码实现就很简单啦：

```c++
for(int st=1; st<(1<<k); st++) {
		seg.build(1,1,n);
		int f=(cnt[st]&1)?1:-1;
		for(int i=1; i<=n; i++) {
			for(int j=0,now=i;j<k; j++) {
				if(st&(1<<j)) {	
					seg.change(1,1,n,pre[now]+1,now,1);
					if(pre[now]) 
						seg.change(1,1,n,pre[pre[now]]+1,pre[now],-1);
				}
				now=pre[now];
				if(!now)break;
			}
			ans+=f*seg.c[1].cnt ;
		}
	}
```

当然，这里的需要把懒标记和值都重置一下才行。

这道题难度还是有的，线段树的一道好题，难度会比 noip 的后两题稍简单一些。

而且综合了容斥这一个知识点，想要单独写出正解还是有点难度的。
