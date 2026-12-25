[题目传送门](https://www.luogu.com.cn/problem/P3176)

- 矩阵优化dp

$m$ 很小，我们可以写出转移矩阵， 那么 $f(x)=G^x$

$\to f(x+y)=G^x\cdot G^y=f(x)\cdot f(y)$

$G'(i)=$ 数字串钦定最后一个数字落在 $i$ 上的方案（矩阵表达）

$G'(i)=\sum_jG'(j)f(s[j+1,i])$

这样做，由于 $f(s[j+1,i])$ 达到了 $10^n$ 方级别，由于矩阵的幂不能用欧拉定理降次，指数得高精度，复杂度还会炸。

考虑优化，设 $d(i,j)=f(s[j+1,i])$

那么有 $d(i,j)=\prod_kf(10^{j-k}s_k)$

我们预处理出 $f(10^kc)$， 然后就有 $d(i,j)=d(i+1,j)\cdot f(10^{j-i}s_i)$，这样可以$O(n^2m^3)$ 的预处理出 $d$。

然后，我们就可以计算 $G'$了，复杂度 $O(n^2m^3)$。

代码：
```cpp
//main
	clr(bs.a);
	rep_(i,0,m-1)bs.a[i][0]=1;
	rep_(i,0,m-1)bs.a[i][i+1]=1; 
	
	
	rep_(i,0,9){
		d[i][0]=Gt(bs,i);
		rep_(j,1,n) {
			d[i][j]=Gt(d[i][j-1],10);	
		}
	}
	
	
	per_(i,n,1){
		rep_(j,i,n) {
			if(i==j)D[i][j]=d[s[i]-'0'][0];
			else{
				D[i][j]=D[i+1][j]*d[s[i]-'0'][j-i];
			}
		}
	}
	
	
	g[0].init();
	rep_(i,1,n){
		rep_(j,0,i-1){
			g[i]=g[i]+(g[j]*D[j+1][i]);
		}
	}
	
	
	cout<<g[n].a[0][0]<<endl;
```
