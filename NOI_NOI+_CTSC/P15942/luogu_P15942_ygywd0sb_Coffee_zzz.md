这是一道通信题。

Azzurro 收到了一个长度为 $L$ 的 $01$ 串，他需要向 Bordeaux 传递这个 $01$ 串。$L$ 的值是 Azzurro 和 Bordeaux 都知道的信息。

Azzurro 可以给 Bordeaux 发送一个 $N \times N$ 的 $01$ 矩阵，但 Chiaro 会选择一条从左上角到右下角的、只会往右和往下走的路径，并将这条路径上的所有数异或 $1$。Bordeaux 需要根据修改后的 $01$ 矩阵计算出原 $01$ 串。

交互库非自适应。

$5$ 秒，$Q$ 组多测，$1 \le Q \le 3\times10^4$，$1 \le L \le 51$，$N=8$。

:::info[题解]

称对角线 $k$ 为所有满足 $i+j=k$ 的格子 $(i,j)$ 组成的集合。

由于被污染的格子是一条由左上角到右下角的路径，因此对于每个 $1 \le k \le 2N-1$，对角线 $k$ 中只会有恰好一个格子的值被翻转。

显然 $(1,1)$ 和 $(N,N)$ 的格子可以提供 $2$ 位信息。对于剩余的 $2N-3$ 条对角线，Azzurro 需要让每条长度为 $p$ 的对角线都传递 $p-1$ 位信息，这样总信息数为 $(n-1)^2+2=7^2+2=51$，满足要求。

我们从 $2$ 到 $2N-2$ 依次考虑每一条对角线。设上一条对角线上被翻转的格子为 $(i,j)$，那么这一条对角线上被翻转的格子一定为 $(i+1,j)$ 和 $(i,j+1)$ 中的一个。因此我们考虑设计一个策略，能够分辨出 Chiaro 到底翻转了这两个格子中的哪一个格子。

对于一条长度为 $p$ 的对角线 $k$，Azzurro 可以用前 $p-1$ 个格子分别传递 $1$ 位信息，并用第 $p$ 个格子记录所有 $i \equiv p \pmod 2$ 且 $i \lt p$ 的格子 $i$ 的值的异或和，用于校验。Bordeaux 只需要检查一下第 $p$ 个格子的信息是否正确，就可以知道 Chiaro 翻转的是 $(i+1,j)$ 和 $(i,j+1)$ 中的奇数位置格子还是偶数位置格子，并推出这条对角线传递的所有信息。

:::

:::success[代码]

```c++
vector<vector<int>> Azzurro(int n, int l, string s) {
	vector<int> val(n*n,0);
    vector<vector<int>> t(n,vector<int>(n,0));
    for(int k=0;k<n*n;k++){
		if(k<l) val[k]=(s[k]=='B');
		else val[k]=0;
	}
	t[0][0]=val[0];
	if(n!=1) t[n-1][n-1]=val[1];
	int tot=2;
    for(int k=1;k<n+n-2;k++){
    	int x=min(k,n-1),sum=0;
		for(int i=x,j=k-x;j<x;i--,j++){
			t[i][j]=val[tot++];
			if(j%2==x%2) sum^=t[i][j];
		}
		t[k-x][x]=sum;
	}
    return t;
}
string Bordeaux(int n, int l, vector<vector<int>> t) {
	vector<int> val(n*n,0);
	string s;
	val[0]=t[0][0]^1,val[1]=t[n-1][n-1]^1;
	int tot=2,las=0;
    for(int k=1;k<n+n-2;k++){
    	int x=min(k,n-1),pos=tot-1,sum=0;
		for(int i=x,j=k-x;j<x;i--,j++){
			if(j==las) pos=tot;
			val[tot++]=t[i][j];
			if(j%2==x%2) sum^=t[i][j];
		}
		if(las==x) continue;
		if(las<k-x) las++,pos++;
		else if(sum==t[k-x][x]&&las%2==x%2) las++,pos++;
		else if(sum!=t[k-x][x]&&las%2!=x%2) las++,pos++;
		val[pos]^=1;
	}
	for(int k=0;k<l;k++) s+=(val[k]==0?'A':'B');
	return s;
}
```

:::
