来一发无脑回滚莫队 + `set` 的题解。

首先思考一个简化版的问题：对于一个集合 $S$，静态地求出其神秘数。

容易想到，在 $S$ 中，若一个元素比那些比它小的元素的和加一还要大，中间就会出现一段无法表示的值域区间。

这启发我们进行如下处理：将 $S$ 的元素从小到大排序后得到 $a$，并找寻满足：

$$
a_p > 1 + \sum_{i=1}^{p-1} a_i
$$

的第一个元素 $p$，此时区间的神秘数即为：

$$
1 + \sum_{i=1}^{p-1} a_i
$$

但是，在多次询问中我们显然无法先排序一个区间再暴力扫动，考虑能不能对无序序列通过一次遍历解决问题。此时不难想到堆排序。原排序方法将元素一个一个插入堆，现在添加步骤即可。

具体来说，我们可以扫一遍序列，如果当前元素大于所累积的 $\textrm{sum}+1$，就将其放入堆中；否则，该元素可以对求和式造成贡献，遂将 $\textrm{sum}$ 加上它。此时堆中的元素可能重新造成贡献，于是建立小根堆，每次尝试取出最小值，若其 $\le \textrm{sum}+1$，就让它出堆并加入 $\textrm{sum}$，并继续尝试取出新的堆顶。扫完后最终答案即为 $\textrm{sum}+1$。

复杂度证明显然，每个元素至多入堆、出堆一次，单次整体询问即为 $\mathcal{O}(n \log n)$。

考虑该做法能不能支持区间的多次询问。不难想到，使用莫队离线处理所有询问，采用上面独立地加入元素的方法。由于这个不好删除，因此使用回滚莫队即可。为了支持撤销，我们实际考虑用 `multiset` 实现更加便捷。

理论复杂度 $\mathcal{O}(n \sqrt{n} \log n)$，计算可得操作次数约为 $5.7 \times 10^8$，调整块长后可以通过。

[最慢数据点 151ms 的提交记录](https://www.luogu.com.cn/record/287269423)。

```cpp line-numbers
#include<set>
#include<vector>
#include<cstdio>
#include<algorithm>
#define N 100002
using std::sort;
using std::multiset;
using std::vector;
using std::min;
char ch;
inline char gc(){
	static char buf[1<<18],*p1=buf,*p2=buf;
	if(p1==p2){
		p2=(p1=buf)+fread(buf,1,1<<18,stdin);
		if(p1==p2) return EOF;
	}
	return *p1++;
}
template<typename _Tp>
inline void read(_Tp &x){
	x=0;
	while((ch=gc())<48);
	do x=(x<<3)+(x<<1)+(ch^48);
	while((ch=gc())>47);
}
template<typename _Tp>
inline void write(_Tp x){
	if(x>9) write(x/10);
	putchar(x%10+48);
} 
const int B=180;
int n,a[N],ans[N],m,curl,curr; 
struct queries{
	int l,r,idx;
	inline bool operator < (const queries &p) const{
		return r<p.r;
	}
};
vector<queries> block[N/B+100];
struct modify{
	int t,s;
	/*
	t=1 : 把 s 删掉
	t=2 : 把 s 加回
	t=3 : 把 sum 设成 s 
	*/
};
struct mo_algo{
	multiset<int> st;
	vector<modify> del;
	int sum;
	inline void ins(int x,bool op){ // 0 表示永久添加一个元素，1 表示暂时添加一个元素 
		if(sum+1<x){
			st.insert(x);
			if(op) del.push_back({1,x});
		}
		else{
			if(op) del.push_back({3,sum});
			sum+=x;
			while(!st.empty() and sum+1>=(*st.begin())){
				sum+=(*st.begin());
				if(op) del.push_back({2,*st.begin()});
				st.erase(st.begin());
			}
		}
	}
	inline void shower(){ // 撤销所有的暂时操作
		for(int i=del.size()-1; i>=0; i--){
			if(del[i].t==1) st.erase(st.find(del[i].s)); 
			else if(del[i].t==2) st.insert(del[i].s);
			else sum=del[i].s;
		}
		del.clear();
	}
	inline void update(){ // 直接清除莫队 
		st.clear();
		del.clear();
		sum=0;
	}
	inline int ask(){
		return sum+1;
	}
}mo;
int main(){
	read(n);
	for(int i=1; i<=n; i++) read(a[i]);
	read(m);
	for(int i=1; i<=m; i++){
		read(curl), read(curr);
		block[(curl-1)/B+1].push_back({curl,curr,i});
	}
	for(int i=1; i<N/B+5; i++){
		if(block[i].empty()) continue;
		sort(block[i].begin(),block[i].end());
		int rd=min(i*B,n), pos=rd, sz=block[i].size()-1;
		mo.update();
		for(int j=0; j<=sz; j++){
			if(block[i][j].r<rd){
				for(int k=block[i][j].l; k<=block[i][j].r; k++) mo.ins(a[k],1);
				ans[block[i][j].idx]=mo.ask();
				if(j!=sz) mo.shower();
				continue;
			}
			while(pos<block[i][j].r) mo.ins(a[++pos],0);
			for(int k=block[i][j].l; k<=rd; k++) mo.ins(a[k],1);
			ans[block[i][j].idx]=mo.ask();
			if(j!=sz) mo.shower();
		} 
	}
	for(int i=1; i<=m; i++) write(ans[i]), putchar('\n');
	return 0;
}
```
