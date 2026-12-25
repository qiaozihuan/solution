来一个大常数的诡异做法。

首先我们发现，$x_i >x_0$ 和 $x_i<x_0$ 的部分是相互独立的，因此考虑分开考虑。

下面考虑跑 $d$ 个单位需要 $t$ 的体力的情况。

对于 $x_i>x_0$，如果使用了 $x_0\sim x_0+cd$ 个补给点，那么需要的体力就是 $g(c)=f(c)+ct$，其中 $f(c)$ 表示使用 $x_0\sim x_0+cd$ 击破所有目标需要的最小体力。

那么接下来就需要计算 $f(c)$，不难想到，令 $\sum_{i=1}^n (x_i-x_0-ad)^2$ 最小和 $\sum_{i=1}^n |x_i-x_0-ad|$ 最小的分配方案是等价的，因此对于 $x_i$ 求出 $a$ 满足 $x_0+ad\le x_i<x_0+(a+1)d$，那么当 $c>a$ 时，贡献为 $(x_i-x_0-cd)^2$，当 $c\le a$ 的时候，贡献为 $\min((x_i-x_0-ad)^2,(x_i-x_0-ad-d)^2)$。

显然，通过离散化加预处理前后缀和，可以在 $\log(n)$ 的时间复杂度内快速求出 $f(c)$。

而 $f(c)$ 显然是一个递减速率逐渐变慢的递减函数，而 $ct$ 是一个递增速率恒定的递增函数，因此 $g(c)=f(c)+ct$ 应该是一个单谷函数，可以二分谷底位置，因此对单个 $t$ 求解 $g(c)$ 的最小值是 $O(\log n\log V)$ 的，我们称这个关于 $t$ 的函数为 $h_1(t)$。

对 $x_i<x_0$ 的情况，由于补给点对称，因此我们可以将 $x_i$ 变换为 $2x_0-x_i$，直接照搬 $x_i>x_0$ 的做法即可，相似的，称关于 $t$ 的函数为 $h_2(t)$。

现在，我们可能需要先跑到右边的最后一个使用的补给点，再跑回来，跑到左边最后一个使用的补给点，或者反过来，显然可以写为 $\min(h_1(2t)+h_2(t),h_1(t)+h_2(2t))$。

此时就得到了一个 $O(m\log n\log V)$ 的做法。

```c++
int f1(int c){//求解 h_1(t) 使用的 f(c)
	int X=x0+c*d;
	int pos=lower_bound(tmp1+1,tmp1+tot1+1,c)-tmp1;
	return pre1[pos-1]+X*X*suf1[0][pos]-2*X*suf1[1][pos]+suf1[2][pos];
}
```

考虑优化。对于求出 $f(c)$ 的过程，我们发现 $\log n$ 来自求出 $pos$ 这个位置。

而我们又想到，当二分值 $mid$ 单调递增时，$pos$ 同样递增。

考虑利用整体二分进行优化，因此处理每一层的位置，利用双指针同步维护 $pos$ 可以将时间复杂度优化至 $O(m\log V)$，同时附带巨大常数，需要大力卡常才能通过。

```c++
int ans[M<<1];
struct Query{
	int t,idx;
}b[M<<1],c[M<<1];
struct Node{
	int l,r;
	int ql,qr;
};
vector<Node>now;
int cal(int c,int pos){
	int X=x0+c*d;
	return pre1[pos-1]+X*X*suf1[0][pos]-2*X*suf1[1][pos]+suf1[2][pos];
}
void work(){
	for(int i=1;i<=2*m;i++)
		ans[i]=LONG_LONG_MAX;
	
	now.push_back({0,1000000000,1,2*m});
	while(!now.empty()){
		vector<Node>nxt;
		
		int pos=1;
		for(auto tmp:now){
			int l=tmp.l,r=tmp.r,ql=tmp.ql,qr=tmp.qr;
			
			int mid=l+r>>1;
			while(pos<=tot1&&tmp1[pos]<mid)
				pos++;
			
			int f1=cal(mid,pos);
			int f2=cal(mid+1,pos!=tot1+1&&tmp1[pos]<mid+1?pos+1:pos);
			int tmpqr=ql-1,tmpql=qr+1;
			for(int i=ql,g1,g2;i<=qr;i++){
				g1=f1+b[i].t*mid;
				g2=f2+b[i].t*(mid+1);
				if(g1==g2)tomin(ans[b[i].idx],g1);
				else if(g1>g2){
					tomin(ans[b[i].idx],g2);
					//l=mid+1,r=r
					c[--tmpql]=b[i];
				}else{
					tomin(ans[b[i].idx],g1);
					//l=l,r=mid-1
					c[++tmpqr]=b[i];
				}
			}
			for(int i=ql;i<=tmpqr;i++)
				b[i]=c[i];
			for(int i=tmpql;i<=qr;i++)
				b[i]=c[i];
			if(mid-1>=l&&ql<=tmpqr)nxt.push_back({l,mid-1,ql,tmpqr});
			if(mid+1<=r&&tmpql<=qr)nxt.push_back({mid+1,r,tmpql,qr});
		}
		now.swap(nxt);
	}
}
```
