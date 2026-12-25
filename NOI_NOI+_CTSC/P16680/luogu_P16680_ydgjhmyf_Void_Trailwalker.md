你发现这道题如果没有 $m'$ 单调递增的话就是玩具装箱，所以你考虑怎么处理这个限制。  
你考虑对每个 $m$ 都开一棵李超树，但是这样做是 $O(n^2logn)$ 的。  
你发现只要 $m_j\le m_i$ 那么 $j$ 就可以转移到 $i$，所以这是一个前缀查询。  
容易发现每次更新都是一次单点修改，所以直接套一个树状数组就可以了。  
实现没有太多细节，李超树动态开点即可。注意要用 int128。  
代码的核心部分：
```cpp
struct LCtree{
	int tot , ls[2000005] , rs[2000005];
	line li[2000005];
	void update(int &i , int l , int r , line o){
		if(!i){
			i = ++tot , li[i] = o;
			return;
		}
		int mid = (l + r) >> 1;
		if(o.val(mid)<li[i].val(mid))swap(o,li[i]);
		if(o.val(l)<li[i].val(l))update(ls[i],l,mid,o);
		if(o.val(r)<li[i].val(r))update(rs[i],mid+1,r,o);
	}
	int query(int i , int l , int r , int x){
		if(!i)return inf;
		int mid = (l + r) >> 1;
		if(mid>=x)return min(li[i].val(x),query(ls[i],l,mid,x));
		else return min(li[i].val(x),query(rs[i],mid+1,r,x));
	}
}tr;
int bit[100005] , n , L , m[100005] , p[100005] , dp[100005];
void update(int i , line o){
	for(;i<=n;i+=lowbit(i))tr.update(bit[i],0,1e9,o);
}
int query(int i , int x){
	int sum = inf;
	for(;i;i-=lowbit(i))sum = min(sum,tr.query(bit[i],0,1e9,x));
	return sum;
}
```  
转移：  
```cpp
for(int i=1;i<=n;i++){
  dp[i] = min((p[i]-L)*(p[i]-L),query(m[i]-1,p[i])+p[i]*p[i]-2*p[i]*L+L*L);
  update(m[i],{-2*p[i],dp[i]+2*p[i]*L+p[i]*p[i]});
}
```
