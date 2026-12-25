## 思路

首先由于搜索树巨大，无法使用单独的 DFS，因为可能进入错误的子节点从而浪费大量的时间；也无法使用 BFS，因为空间需求太大。所以使用 IDDFS。[不会的点这里](https://oi-wiki.org/search/iterative/)。

接下来发现 TLE 了，考虑剪枝。

+ 对 IDDFS 本身的优化

发现不止可以限制层数，还可以限制分数的最小值（通过控制分母的最大值来实现）这里选取每次 $\times 10$ 的方法来减小搜索树的规模。

+ 卡扩展子树时的上下界

在扩展子树时，我们发现有相当一部分的分数是不可能的。

对于下界：比上一个分数 $lst$ 大，所以至少有 $lst+1$，并且不能超过当前剩余的分数大小，即 $\frac{1}{x} < \frac{a}{b}$ 移项之后变成 $x>\frac{b}{a}$ 因为是整数所以 $x \ge \lceil \frac{b}{a} \rceil$ 两者取更小的就可以了。

对于上界：不小于限制的分数最小值且假设从这个开始，后面的全部设为 $\frac{1}{i}$ ，那么必须使得 $\frac{maxd+1-d}{i} > \frac{a}{b}$ 如果不行的话自然全都不行，因为这是最优的情况。移项之后变成 $\frac{b(maxd+1-d)}{a}>i$ 跟上面一样将左边向上取整将 $>$ 变成 $\ge$。两者取更大的。

详见代码。

+ 对于最后两层的优化 

这样可以 AC 除了最后一个点以外的其他点。

```570 877``` 这组数据将搜索树变得极大导致无法很快的求出来。发现最后两个数在恶劣的情况下都会变得很大，我们运用初中数学知识设出来：

$$\frac{1}{x}+\frac{1}{y}=\frac{a}{b}$$

然后通分后变成 $\frac{x+y}{xy}=\frac{a}{b}$。

因为都是整数，所以有：

$\begin{cases}
x+y=ka\\
xy=kb
\end{cases}$

那么根据韦达定理，我们只用解 $-y^2+kay-kb=0$ 这个东西的两个解就行了。

算出 $\Delta = k^2a^2-4kb$ 然后求根公式得到:

$\begin{cases}
x=\frac{ka-\sqrt{\Delta}}{2}\\
y=\frac{ka+\sqrt{\Delta}}{2}
\end{cases}$

在计算时枚举 $k$ 注意 $\Delta >0$，因为等于 $0$ 时两根相等不符合定义，可以卡 $k$ 的下界。并且注意到 $x$ 和 $y$ 都小于规定的最大分母，同样用来卡上界，设最大分母是 $C$ 那么 $x+y=ka<2C$ 并且 $xy=kb<C(C-1)$。则 $k<\frac{2C}{a}$ 且 $k<\frac{C(C-1)}{b}$。
就可以通过了。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long 
using namespace std;
int a,b,maxd,maxs,flag,al,del,ax,bx,tmp,path[15],ans[15];
double sum;
void dfs(int d,int lst,int aa,int bb){
	if(d==maxd){
		if(bb%aa!=0||bb/aa>maxs||bb/aa<=lst) return ;
		flag=true;
		path[maxd]=bb/aa;
		if(path[maxd]<ans[maxd]){
			for(int i=1;i<=maxd;i++){
				ans[i]=path[i];
			}
		}
		return ;
	}
	if(d==maxd-1){
		for(int k=4*bb/aa/aa+1;k<min(2*maxs/aa,maxs*(maxs-1)/bb);k++){
			del=aa*aa*k*k-4*bb*k;tmp=sqrt(del);
			if(tmp*tmp!=del||(aa*k-tmp)%2==1) continue;
			ax=(aa*k-tmp)/2;bx=(aa*k+tmp)/2;
			if(ax>maxs||bx>maxs) return ;
			flag=true;
			path[d]=ax;path[d+1]=bx;
			if(path[d+1]<ans[d+1]){
				for(int i=1;i<=maxd;i++){
					ans[i]=path[i];
				}
			}
			return ;
		}
		return ;
	}
	int l=ceil(bb*1.0/aa),r=ceil((maxd+1-d)*bb*1.0/aa);
	r=min(r,maxs);
	l=max(l,lst+1);
	for(int i=l;i<=r;i++){
		int na=i*aa-bb,nb=i*bb;
		int tmp=__gcd(na,nb);
		na/=tmp,nb/=tmp;
		path[d]=i;
		dfs(d+1,i,na,nb);
	}
}
signed main(){
	cin.tie(0);
	cout.tie(0);
	ios::sync_with_stdio(false);
	cin>>a>>b;
	sum=a*1.0/b;
	memset(ans,0x7f,sizeof ans);
	for(maxd=1;maxd;maxd++){
		for(maxs=10;maxs<=10000000;maxs*=10){
			dfs(1,0,a,b);
			if(flag==true){
				for(int i=1;i<=maxd;i++) cout<<ans[i]<<" ";		
				return 0;
			}
		}
	} 
	return 0;
}
```
