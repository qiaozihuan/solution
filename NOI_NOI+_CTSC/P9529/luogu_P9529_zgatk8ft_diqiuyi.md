看到有篇题解说他的做法是目前最优，但是我好像只需要大约 $25500$ 次（并且没有怎么卡）？

考虑怎么找到一个一流团子串。显然有一个需要候选序列长度次询问的做法，即把每个数去掉，再看是否合法，如果不合法就意味着必须选上。我们找 $m$ 次可以做到 $O(n^2m)$ 次询问。

注意到当序列较长时，我们随机删掉较多位置后也很有可能合法，所以我们考虑设一个阈值 $B$，当序列长度 $len>Bn$ 时，以一个较小的概率删掉部分数，再继续递归下去；否则我们直接用 $O(len)$ 次询问找即可。我们直接对每个数以 $\dfrac{1}{n}$ 的概率删掉它就可以做到大约 $37500$ 次。可以实现得精细一些，在较长时以更大的概率删数，随便优化一下就可以做得更好。例如当删除概率 $p=\dfrac{n^2}{len}$ 时可以做到大约 $25500$ 次。
```cpp
mt19937 rnd(time(0));
void solve(int n,int m,vector<int> &v){
	if(m==1) return Answer(v);
	vector<int> v1=v,vv;
	int tot=0;
	while(v1.size()>2*n){
		int p=(n==4?2:n/(v1.size()/n));
		vv.clear();
		for(int x:v1)
			if(rnd()%p)	
				vv.push_back(x);
		if(vv.size()==v1.size()||vv.size()<n) continue;
		if(Query(vv))
			v1=vv,tot=0;
	}
	vv=v1;
	int cnt=0;
	for(int x:vv){
		v1.erase(lower_bound(v1.begin(),v1.end(),x));
		if(cnt<n&&!Query(v1))
			v1.insert(lower_bound(v1.begin(),v1.end(),x),x),cnt++;
	}
	Answer(v1);
	for(int x:v1) v.erase(lower_bound(v.begin(),v.end(),x));
	return solve(n,m-1,v);
}
void Solve(int n,int m){
	vector<int> vc;
	for(int i=1;i<=n*m;i++)
		vc.push_back(i);
	solve(n,m,vc);
}
```
