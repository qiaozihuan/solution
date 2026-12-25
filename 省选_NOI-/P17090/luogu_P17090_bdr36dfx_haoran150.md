这里是一个在线倍增的题解，也是我认为考场上比较好想的思路。

首先我们通过分析入队规则，可以发现只有比当前队首还大的才能成为队首（废话），而且第一个队首是 $a_l$。

因此，以 $a_l$ 为开头的最长上升子序列就是所有历史队首，我们记作升元素。对应的不是历史队首的元素我们记作非升元素。例如序列 `1 4 2 3 8 7 9 6` 中 1、4、8、9 就是升元素。

那么什么时候会弹出队尾呢？需要新来元素比队尾大。于是还是以序列 `1 4 2 3 8 7 9 6` 为例，将所有升元素剔除，`2 3 7 6` 中只要判断后一个元素是否大于前一个元素，就能判断前一个元素作为队尾时，是否会被删去。

现在，所有的理论分析已经结束，那么我们应该如何实现呢？可以想到升元素的寻找可以单调栈预处理，但是暴力跳复杂度显然爆炸，那么我考虑倍增跳。

首先将 $a_i$ 的后一个升元素用单调栈处理出来，中间那些点由于是连续的，我们一个单点加区间查的数据结构维护一下就好。

考虑倍增的两个衔接点会不会出现问题，我们少计算的是上一个倍增块内的最后一个非升元素和下一个倍增块内第一个非升元素贡献，记录一下并且加上即可。

对于一个只有两段有升元素的序列，它的最后一个非升元素就是右端点减一。

而对于一个作为升元素的点以后的第一个非升元素要么是它后面一个升元素的第一个非升元素，要么是第一个比它小的元素。

这个写法最烦人的地方是逆天的边界判定，注意这个即可。我使用的是 `-1` 标记边界，不过写的比较繁琐，建议使用 `0` 和 `n+1` 作为边界写法会简单很多。

:::success[code]
```cpp
#define N 500005
#define P 19
#define int long long
int n,q,a[N],jump[N][25],val[N][25],stk[N],top = 0,pre[N];
int c[N],bel[N][25],aft[N];
vector<int> deq;
void add(int x,int v){
	for(;x<=n;x+=x&-x) c[x]+=v;
	return ;
}
int query(int x){
	int res = 0;
	for(;x;x-=x&-x) res += c[x];
	return res;
}
int query(int l,int r){
	if(l>r) return 0;
	return query(r)-query(l-1);
}
signed main(){
	read(n,q);
	for(int i=1;i<=n;++i){
		read(a[i]);
		deq.emplace_back(a[i]);
		if(i>1&&a[i]>a[i-1]) add(i,1); 
	}
	top = 0;
	for(int i=n;i;--i){
		while(top&&a[stk[top]]<=a[i]) --top;
		jump[i][0] = (top?stk[top]:-1);
		bel[i][0] = (jump[i][0]-1>i?jump[i][0]-1:-1);
		val[i][0] = query(i+2,jump[i][0]-1);
		stk[++top] = i;
	}
	top = 0;
	for(int i=n;i;--i){
		while(top&&a[stk[top]]>a[i]) --top;
		if(!top) aft[i] = (~jump[i][0]?aft[jump[i][0]]:-1);
		else if(jump[i][0]==-1||aft[jump[i][0]]==-1) aft[i] = stk[top];
		else aft[i] = min(stk[top],aft[jump[i][0]]);
		stk[++top] = i;
	}
	for(int i=n;i;--i){
		int j = 0;
		if(~jump[i][0])
		for(j=1;j<=19;++j){
			jump[i][j] = jump[jump[i][j-1]][j-1];
			val[i][j] = val[i][j-1]+val[jump[i][j-1]][j-1];
			if(aft[jump[i][j-1]]!=-1&&
			(jump[i][j]==-1
			||aft[jump[i][j-1]]<jump[i][j])
			&&bel[i][j-1]!=-1){
				val[i][j] += (a[bel[i][j-1]]<a[aft[jump[i][j-1]]]);
			}
			bel[i][j] = max(bel[i][j-1],bel[jump[i][j-1]][j-1]);
			if(jump[i][j]==-1) break;
		}
		for(++j;j<=19;++j){
			jump[i][j] = jump[i][j-1],val[i][j] = val[i][j-1],bel[i][j] = bel[i][j-1];
		}
	}
	while(q--){
		int l,r,ans;
		read(l,r);
		ans = r-l+1;
		int lst = -1,pos = 0,nxt;
		while(~jump[l][0]&&jump[l][0]<=r){
			for(int i=19;i>=0;--i){
				if(~jump[l][i]&&jump[l][i]<=r){
					pos = jump[l][i];
					nxt = bel[l][i];
					ans -= val[l][i];
					ans -= (1<<i);
					break;
				}
			}
			if(~lst&&~aft[l]&&aft[l]<pos) ans-=(a[lst]<a[aft[l]]);
			lst = max(lst,nxt);
			l = pos;
		}
		ans -= query(l+2,r)+(~lst&&l+1<=r&&a[lst]<a[l+1]);
		write(ans,'\n');
	}
    return 0;
}
```
:::
