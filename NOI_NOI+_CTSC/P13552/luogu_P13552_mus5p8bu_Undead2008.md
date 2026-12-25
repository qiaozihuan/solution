首先使用调整法观察终态，即观察解的结构，$(A+B)\operatorname {bitand} C$ 肯定是要劣于 $(A\operatorname {bitand} B)+C$ 的。因为前者肯定 $\le C$，后者肯定 $\ge C$。

所以加操作放在最后进行。问题转化成划分 $k$ 个不交子集使得集合内按位与之和最大。

弱化问题，大眼观察到 $k=2$ 和正解关系可能较大，对其进行思考。

手动去除所有 $a_i$ 都有的 $1$ 位，则最后两数相加不存在进位。答案的某一位为 $1$ 当且仅当某个子集只包含该位为 $1$ 的数，这样按位从高往低贪心确定集合即可解决。

对于一般情况仍然按位从高往低贪心地划分集合，可以通过相似的方法类推出结论：对于某一位，如果有 $<k$ 个数在该位为 $1$，则最优解一定对于这些数中的每个数自成一个集合。否则，该位为 $0$ 的数一定在同一个集合中，可以直接将这些数变成它们的按位与，然后继续决策下一位。

::::info[该结论的证明]

如果有一个在该位为 $1$ 的数和在该位为 $0$ 的数进行了不必要的结合，则将它们拆开。现在的问题在于拆开来的该位为 $0$ 的数和别的数结合答案是否会变劣。

如果有一个该位为 $1$ 的数 $C$，两个该位为 $0$ 的数 $A$ 和 $B$，则 $A+C\operatorname {bitand} B\le A+B= A\operatorname{bitor} B+A\operatorname{bitand} B\le C+A\operatorname{bitand} B$。

所以除非有 $k$ 的限制，一定不会有超过一个按位与满足该位为 $0$ 的集合。结论得证。

::::

使用 vector 模拟即可做到 $O(n\log v)$。


::::info[给出带有详细注释的，关键部分的代码：]

```cpp
void Solve(vector<int>V,int K,int Dig){
	//当前数的集合为 V，划分成 K 个子序列，当前决策的是第 Dig 个二进制位
	if(Dig<0)return;
	int Up=0;
	for(int i=0;i<V.size();i++)Up+=(V[i]&(1<<Dig))!=0;
	if(Up<K){
		vector<int>Nw;
		for(int i=0;i<V.size();i++)
			if((V[i]&(1<<Dig))!=0)Ans+=V[i],K--;//当前位为 1，自成一个集合
			else Nw.push_back(V[i]);//否则递归下去继续决策
		Solve(Nw,K,Dig-1);
	}else{
		Ans+=(1ll<<Dig)*(K-1);//至多会有一个按位与该位为 0 的集合
		vector<int>Nw;
		int Or=-1;
		for(int i=0;i<V.size();i++)
			if((V[i]&(1<<Dig))!=0)Nw.push_back(V[i]-(1<<Dig));//记得去掉当前 Dig 二进制位的值，避免后续出问题
			else Or=(Or==-1?V[i]:(Or&V[i]));
		if(Or!=-1)Nw.push_back(Or);//将所有该位为 0 的数替换成按位与，表示一定放在同一集合中
		else Ans+=(1ll<<Dig);//该位所有数都为 1，皆大欢喜，所有集合都为 1
		Solve(Nw,K,Dig-1);
	}
}
```

::::
