题意已经够简洁了不再赘述。

思路：[双倍经验](https://www.luogu.com.cn/problem/P3567)。两道题相差不大，空间小了一点，但是问题不大，直接上主席树。

那么怎么求大于一半的数呢？我们可以在查询的时候处理。将当前区间分成左右两部分，如果一部分的数字数量超过一半，那么就往那一部分继续寻找。因为如果有一部分的数字数量大于一半，那么那一部分就有可能有超过一半的数字，另一部分一定没有超过一半的数字。

代码：
```cpp
inline int query(int x,int lx,int l,int r,int pos){
	if(l==r)return l;//找到了
	int mid=l+r>>1;
	int v=val[ls[lx]]-val[ls[x]];//左边数字数量
	v*=2;
	if(v>pos)return query(ls[x],ls[lx],l,mid,pos);//左边数字数量超过一半
	v=val[rs[lx]]-val[rs[x]];//右边数字数量
	v*=2;
	if(v>pos)return query(rs[x],rs[lx],mid+1,r,pos);//右边数量超过一半
	return 0;//没有一边超过一半
}
```

然后接下来就肯定会做了，代码就不放了，会的都会。

[记录](https://www.luogu.com.cn/record/223920489)。
