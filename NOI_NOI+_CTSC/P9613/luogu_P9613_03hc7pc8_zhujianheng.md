这不是我们 ABC458F 吗？看到这个我们就想到 AC 自动机上面搞个 DP，给结尾点打个后缀禁令标志，然后转移简单，设 $f_{i,j}$ 表示长度为 $i$ 的字符串 AC 自动机状态为 $j$。应该是 $O(nV^2)$ 的转移，但是观察到 $n$ 远大于 $V$，$V$ 还只有 $100$。直接矩阵快速幂就可以了。时间复杂度 $O(V^3 \log n)$。

核心代码：

```
int main(){
	cin>>n>>k;
	for(int i=1;i<=k;i++){
		int l;
		cin>>l>>s[i];
		insert(s[i]);
	}
	buildACA();
	for(int u=0;u<=nTrie;u++){
		if(x(u)) continue;
		for(int i=0;i<26;i++){
			int v=son(u,i);
			if(!x(v)) f.g[u][v]++;
		}
	}
	qpow(n);
	for(int i=0;i<=nTrie;i++) (cnt+=ans.g[0][i])%=MOD;
	cout<<cnt<<endl;
	return 0;
}
```
