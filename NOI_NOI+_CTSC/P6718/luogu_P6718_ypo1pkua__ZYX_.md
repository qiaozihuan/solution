好题，我很喜欢。场上做了三个小时不会的 T2。

不难发现这个操作是可逆的，如果你将一个序列变成了 $\{1,2,\cdots,n\}$，那么要从 $\{1,2,\cdots,n\}$ 变回原序列的话只需要将操作序列 $\text{reverse}$ 做一遍就可以了。

这告诉我们可以考虑一个 $\{a_1,a_2,\cdots,a_n\} \to \{1,2,\cdots,n\} \to \{b_1,b_2,\cdots,b_n\}$ 的操作顺序。

所以只要能够做一个序列的排序就会做这个题。

然后考虑分治做一个类似归并排序的东东，首先我们假设 $[l,mid]$ 和 $[mid+1,r]$ 均有序，一次操作相当于是你希望将 $[l,r]$ 中小于中位数的放到 $[l,mid]$ 去，大于中位数的放到 $[mid+1,r]$ 去。

这个怎么做？首先我们看 $[l,mid]$ 与 $[mid+1,r]$ 值域不交的情况。

## 情况 1

![](https://cdn.luogu.com.cn/upload/image_hosting/w42lxp76.png)

显然直接合并。不用操作。

## 情况 2

![](https://cdn.luogu.com.cn/upload/image_hosting/5xcbcwxc.png)

考虑将 $[l,mid]$ 段和 $[mid+1,r]$ 段分别翻转之后拼成一个大的下降段。

![](https://cdn.luogu.com.cn/upload/image_hosting/y0by898f.png)

![](https://cdn.luogu.com.cn/upload/image_hosting/ezmjwbuc.png)

然后再对这个大的下降段整体翻转就可以了。

## 情况 3

![](https://cdn.luogu.com.cn/upload/image_hosting/0r3cm1gm.png)

两个段有交的，在值域上再次进行划分，取中位数将他们分成四段。直接对我标出的蓝色段做情况 2 的合并操作。得到：

![](https://cdn.luogu.com.cn/upload/image_hosting/5pseca72.png)

于是成功将小于等于中位数的数都划分到了 $[l,mid]$ 中。大于中位数的数都划分到了 $[mid+1,r]$ 中。

此时递归左右两个子问题即可。

---

于是你会了两个有序段的合并。在操作 $[l,r]$ 之前首先递归将 $[l,mid]$ 段和 $[mid+1,r]$ 操作成有序的，然后合并即可。

复杂度不太会证，感性理解一下大概是 $O(n\log^2n)$ 的。

我严肃宣布本题代码难度为零，所以不放代码了。
