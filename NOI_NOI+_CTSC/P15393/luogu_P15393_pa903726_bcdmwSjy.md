这道题其实没有那么难，但是我当时就是没想出来 /ll

题目看上去要求我们先做 $IFWT$ 再乘 $2^n$，但是实际上这就相当于直接做一次 $FWT$。

然后我们再来理解一下评分标准，如果要获得满分，那么有 $(\log_2C_1)-n-2<=0$，即最多进行 $4\times2^n$ 次加法。

直接进行 $FWT$ 的时间复杂度是 $O(n2^n)$ 的，可以得到 31 分。

我们想一个贪心的剪枝，由于递归计算 $FWT$ 时先计算左侧还是右侧对结果没有影响，所以我们可以优先递归右侧，如果右侧有非零值就直接返回，否则再递归左侧。这在随机数据下表现得非常好，但是仍然会被卡（比如全零的情况）。

```cpp
S find(S *a,int n,int pos,int u){
	if (n==1) return a[0];
	int m=n>>1;
	for (int i=0;i<m;i++){
		const S u=a[i],v=a[i+m];
		a[i]=u+v;
		a[i+m]=u+(-v);
	}
	if (pos+m<=u){
		S ans=find(a+m,m,pos+m,u);
		if (not isempty(ans)) return ans;
		return find(a,m,pos,u);
	}else{
		return find(a,m,pos,u);
	}
}
```

提交发现只有三个点超出限制，但是仍然为 31 分。

我们继续进行优化。我们考虑还能怎么进行剪枝，在这一层的变换结束后，我们先检查右侧是否全为零，如果全为零，那么就没有继续向下计算的必要了，因为给零相加减的结果一定还是零，此时直接递归左侧即可。

```cpp
S find(S *a,int n,int pos,int u){
	if (n==1) return a[0];
	int m=n>>1;
	for (int i=0;i<m;i++){
		const S u=a[i],v=a[i+m];
		a[i]=u+v;
		a[i+m]=u+(-v);
	}
	if (pos+m<=u){
		bool flag=true;
		for (int i=0;i<m;i++){
			if (not isempty(a[i+m])){
				flag=false;
				break;
			}
		}
		if (not flag){
			S ans=find(a+m,m,pos+m,u);
			if (not isempty(ans)) return ans;
			return find(a,m,pos,u);
		}else{
			return find(a,m,pos,u);
		}
	}else{
		return find(a,m,pos,u);
	}
}

S solve(int n,S *a,int p){
	n=1<<n;
	return find(a,n,0,p);
}
```

提交发现 AC 了。我们再来分析一下加法次数，如果向右递归返回了空，那么说明右侧在变换后全为零，这会就被剪掉。由此得出，每层最多进行两次变换，次数最多为 $2\times(2^n+2^{n-1}+2^{n-2}+\dots)\le4\times2^n$，刚好可以通过。
