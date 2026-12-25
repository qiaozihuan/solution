范围告诉我们大概率是状压。

先考虑朴素的做法，因为枚举过的点和包括在独立集内的点会对答案产生影响，所以在 dp 的时候这两个都要记录，然后在转移的时候还要 $n^2$ 枚举距离，所以复杂度是 $O(2^{2n}n^2)$ ，显然是过不去的。

考虑如何优化，发现一个点被选上之后会使得周围的点都不能选上，所以我们可以把能加入独立集的点和它周围所有点打包加入状压，这样就不用考虑独立集的点是啥了，因为这些点直接打包加入就对别的点没有影响了。

贡献怎么算呢？就是把加入独立集的点放在第一个，他周围的点随便在后面插入就好了。

还有就是对于每种选点我们只需要保留独立集个数最多的部分。

主要代码长这样。

```cpp
for(int i=0;i<(1<<n);i++){
		for(int j=0;j<n;j++){
			if(((1<<j)&i)==0){
				int fl=(1<<j);
				for(int k=0;k<n;k++){
					if(k==j)continue;
					if(g[j][k]==1){
						fl|=(1<<k);
					}
				}
//				cout<<i<<' '<<j<<' '<<fl<<endl;
				if(maxx[i|fl]==maxx[i]+1){
					dp[i|fl]+=dp[i]*A[n-popcount(i)-1][popcount(fl)-popcount(fl&i)-1]%mod;
					dp[i|fl]%=mod;
				}else if(maxx[i|fl]<=maxx[i]){
					maxx[i|fl]=maxx[i]+1;
					dp[i|fl]=dp[i]*A[n-popcount(i)-1][popcount(fl)-popcount(fl&i)-1]%mod;
				}
			}
		}
	}
```
