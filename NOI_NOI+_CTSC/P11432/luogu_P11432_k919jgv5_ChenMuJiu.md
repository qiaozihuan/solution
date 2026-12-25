## 1. Description

在一条数轴的每个整数点上有一盏点亮的灯

有若干个要求，每个要求形如 $(l,r,t)$，表示需要熄灭 $[l,r]$ 区间内的所有灯，且在 $t$ 时刻之前不能熄灭这个区间内的任意一盏灯。

在初始时刻，你在原点处，在每个时刻，可以选择向左移动一个单位，向右移动一个单位，或者在原地不动，当你与一盏点亮的灯重合时，可以不消耗任何时间关掉这盏灯，问最少需要多少时间来满足所有要求。

## 2. Solution

首先熄灭 $[l,r]$ 这个区间内的所有灯显然是诈骗的条件，你不可能走到中间才开始关灯，因为这样一定不如在 $l$ 或 $r$ 等到 $t$ 时刻在顺着关过去优，所以可以将要求转换为在 $t$ 时刻及以后熄灭 $l$ 和 $r$ 两盏灯。

这样转换以后，这个问题就类似于[这道题](https://www.luogu.com.cn/problem/P1220)了，那么我们参照这道题，定义状态为 $f_{l,r,0/1}$，表示剩下 $[l,r]$ 的灯没关，现在在 $l$ 或 $r$，需要的最少时间。

转移是显然的：
$$
f_{l,r,0}=\max(t_l,f_{l-1,r,0}+1,f_{l,r+1,1}+r+1-l)\\
f_{l,r,1}=\max(t_r,f_{l-1,r,0}+r-l+1,f_{l,r+1,1}+1)
$$
其中 $t_x$ 表示可以关闭 $x$ 这盏灯的最早时间。

但是我们发现 $l,r$ 的值域很大，需要离散化，所以转移对应就变成了：
$$
f_{l,r,0}=\max(t_l,f_{l-1,r,0}+x_l-x_{l-1},f_{l,r+1,1}+x_{r+1}-x_l)\\
f_{l,r,1}=\max(t_r,f_{l-1,r,0}+x_r-x_{l-1},f_{l,r+1,1}+x_{r+1}-x_r)
$$
其中 $x_i$ 表示离散化后 $i$ 对应的值。

这样的空间复杂度是 $O(n^2)$，但是有 $8$ 倍的常数，所以会 MLE，考虑优化空间。

我们发现长度为 $len$ 的状态都是从长度为 $len+1$ 的状态转移过来的，因此使用滚动数组优化空间，而由于长度是枚举得出的，所以状态只需要记录左端点即可，那么空间复杂度就是 $O(n)$ 的了。  

## 3. Code

```c++
/*by qwer6*/
/*略去缺省源与快读快写*/
const int N=5005;
int n,tot,ans;
int x[N<<1],t[N],tmp[N<<1],val[N<<1],f[N<<1][2],g[N<<1][2];
signed main(){
	read(n);
	for(int i=1;i<=n;i++)
		tmp[i]=read(x[i]),tmp[i+n]=read(x[i+n]),read(t[i]);
	sort(tmp+1,tmp+2*n+1);
	tot=unique(tmp+1,tmp+2*n+1)-tmp-1;
	for(int i=1,p;i<=2*n;i++){
		p=lower_bound(tmp+1,tmp+tot+1,x[i])-tmp;
		tomax(val[p],i>n?t[i-n]:t[i]);
	}
	g[1][0]=max(val[1],tmp[1]);;
	g[1][1]=max(val[n],tmp[tot]);
	for(int i=tot-1;i>=1;i--){
		for(int l=1,r=i;r<=tot;l++,r++){
			f[l][0]=f[l][1]=8e18; 
			if(l>1){
				tomin(f[l][0],max(val[l],g[l-1][0]+tmp[l]-tmp[l-1]));
				tomin(f[l][1],max(val[r],g[l-1][0]+tmp[r]-tmp[l-1]));
			}
			if(r<tot){
				tomin(f[l][0],max(val[r],g[l][1]+tmp[r+1]-tmp[l]));
				tomin(f[l][1],max(val[r],g[l][1]+tmp[r+1]-tmp[r]));
			}
		}
		for(int l=1,r=i;r<=tot;l++,r++)
			g[l][0]=f[l][0],g[l][1]=f[l][1];
	}
	ans=8e18;
	for(int i=1;i<=tot;i++)
		tomin(ans,min(f[i][0],f[i][1]));
	write(ans);
}
```
