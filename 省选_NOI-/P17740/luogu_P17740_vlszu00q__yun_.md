> **途径 (walk)**：途径是连接一连串顶点的边的序列，可以为有限或无限长度．形式化地说，一条有限途径 $w$ 是一个边的序列 $e_1, e_2, \ldots, e_k$，使得存在一个顶点序列 $v_0, v_1, \ldots, v_k$ 满足 $e_i = (v_{i-1}, v_i)$，其中 $i \in [1, k]$．这样的途径可以简写为 $v_0 \to v_1 \to v_2 \to \cdots \to v_k$．通常来说，边的数量 $k$ 被称作这条途径的 **长度**（如果边是带权的，长度通常指途径上的边权之和，题目中也可能另有定义）．
> 
> **迹 (trail)**：对于一条途径 $w$，若 $e_1, e_2, \ldots, e_k$ 两两互不相同，则称 $w$ 是一条迹．

来自 OI-wiki。

假设我们已经求出了 $n$ 的答案，考虑新增 $2$ 个点，我们可以按照下图中的方式将新增的边划分成两条长为 $n$ 和 $n+1$ 的迹，这样我们就得到了 $n+2$ 的答案。

![](https://cdn.luogu.com.cn/upload/image_hosting/wzyymito.webp)

黑点表示原来的点，绿点表示新增的点，黑点之间的边未画出。

我们可以求出，$n=3$ 和 $n=4$ 的答案，如下图。

![](https://cdn.luogu.com.cn/upload/image_hosting/w3j5bj1n.webp)

这样我们可以根据 $n$ 的奇偶性，从 $3$ 或 $4$ 扩展得出答案，$n=2$ 时特判掉即可。

```cpp
void solve(){
	int n;read(n);
	if(n&1){
		write("1 2\n1 3 2\n");
	}
	else{
		write("1 2\n");
		if(n==2)return ;
		write("3 1 4\n2 3 4 2\n");
	}
	for(int i=5^(n&1);i<=n;i+=2){
		write(i);
		for(int j=1;j<i;j++){
			Space,write(j);
			if((n&1)&&j==(i>>1))Endl,write(j);
			Space,write(i+(j&1));
			if(!(n&1)&&j==(i>>1))Endl,write(i+(j&1));
		}
		Space,write(i+(~n&1)),Endl;
	}
}
```
