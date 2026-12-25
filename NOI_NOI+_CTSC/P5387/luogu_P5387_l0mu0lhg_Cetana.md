upd：

- 2026/05/31：修改笔误。

---

有魔丸把题给我看的时候说的是**可重整数集合**。。。

---

### 简要观察

记 $hp_x$ 为 $x$ 二进制下最高位的权值，则打表发现 $sg_x=x-hp_x+1(x>0)$。

证明的话考虑对于任意自然数 $k$，$2^k$ 只能操作到 $0$，即 $sg_{2^k}=1$；对于 $p\in(2^k,2^{k+1})$，我们容易归纳证明 $sg_p=sg_{p-1}+1$。

---

那么我们现在考虑求选 $n$ 个数，使得他们 $sg$ 值异或和为 $0$ 的方案数。

显然这是一个异或卷积，我们有 $Ans=[z^{\varnothing}](\sum\limits_{i=1}^mz^{sg_i})^n$，记 $F=\sum\limits_{i=1}^mz^{sg_i}$。

由卷积定理，我们有 $FWT(F^n)=FWT(F)^n$，应此我们先做一次 FWT，然后 $f_i\leftarrow f_i^n$，再 IFWT 回去就可以了。

总时间复杂度 $O(m\log m+m\log n)$。

---

:::success[Code]
```cpp
int n,m,Log[1000005],sg[1000005],f[1<<20];
void sol(){
	read(n);read(m);
	for(int i=2;i<=m;i++)Log[i]=Log[i>>1]+1;
	for(int i=1;i<=m;i++)sg[i]=i-(1<<Log[i])+1;
	for(int i=1;i<=m;i++)f[sg[i]]++;
	FWT(f,1<<20,1);
	for(int i=0;i<(1<<20);i++)f[i]=fpow(f[i],n);
	FWT(f,1<<20,-1);
	int ans=sub(fpow(m,n),f[0]);
	print(ans);
}
```
:::
