## 题意
给定数列 $a_1,a_2,a_3...a_n$，进行 $m$ 次操作，每次给定 $l_i,r_i,x_i$ 表示给序列第 $l_i$ 到第 $r_i$ 个元素加上 $x_i$。

记 $a_{i,j}$ 表示在第 $j$ 轮序列第 $i$ 个数的值是多少，给定 $q$ 次询问，询问包含 $l_k,r_k,x_k,y_k$ 求 $\sum_{i=l_k}^{r_k}\sum_{j=x_k}^{y_k}a_{i,j}^{2}$ 的值，答案对 $10^9 + 7$ 取模。
## 思路
将式子变形为

$$
\sum_{i=1}^{y_k}\sum_{j=l_k}^{r_k}a_{j,i}^{2}-\sum_{i=1}^{x_k-1}\sum_{j=l_k}^{r_k}a_{j,i}^{2}
$$

设现在做到第 $k$ 次修改，考虑维护

$$
ans_{l,r}=\sum_{i=1}^{k}\sum_{j=l}^{r}a_{j,i}^{2}
$$

考虑该区间加一个数 $x_1$ 进行一次修改，上述式子将变成

$$
ans_{l,r}=\sum_{i=1}^{k}\sum_{j=l}^{r}a_{j,i}^{2}+\sum_{i=l}^{r}(a_{i,k}+x_1)^2
$$

拆开变成

$$
ans_{l,r}=\sum_{i=1}^{k} \sum_{j=l}^{r}a_{j,i}^{2}+\sum_{i=l}^{r}(a_{i,k}^2+2\times a_{i,k}\times x_1+x_1^2)\\

ans_{l,r}=\sum_{i=1}^{k} \sum_{j=l}^{r}a_{j,i}^{2}+\sum_{i=l}^{r}a_{i,k}^2+\sum_{i=l}^{r}2\times a_{i,k}\times x_1+\sum_{i=l}^{r}x_1^2\\
ans_{l,r}=\sum_{i=1}^{k} \sum_{j=l}^{r}a_{j,i}^{2}+\sum_{i=l}^{r}a_{i,k}^2+2\times x_1\times \sum_{i=l}^{r}a_{i,k}+(r-l+1) \times x_1^2
$$

考虑对该区间再进行一次操作 $x_2$,式子的变化

$$
ans_{l,r}=\sum_{i=1}^{k} \sum_{j=l}^{r}a_{j,i}^{2}+\sum_{i=l}^{r}a_{i,k}^2+2\times x_1\times \sum_{i=l}^{r}a_{i,k}+(r-l+1) \times x_1^2+ \sum_{i=l}^{r}(a_{i,k}+x_2)^2+2\times x_1\times \sum_{i=l}^{r}(a_{i,k}+x_2)+(r-l+1) \times x_1^2
$$

化简得

$$
ans_{l,r}=\sum_{i=1}^{k} \sum_{j=l}^{r}a_{j,i}^{2}+2 \times \sum_{i=l}^{r}a_{i,k}^2+2\times(\sum_{i=l}^{r}a_{i,k}) \times(2\times x_1+x_2)+(r-l+1)((x_1+x_2)^2+x_1^2)
$$

假设加了 $k1$ 次，第 $i$ 次修改的数为 $x_i$ 归纳得

$$
ans_{l,r}=ans_{l,r}+k1\times \sum_{i=l}^{r}a_{i,k}^2+2\times(\sum_{i=l}^{r}a_{i,k}) \times(\sum_{i=1}^{k1}\sum_{j=1}^{i}x_j)+(r-l+1)(\sum_{i=1}^{k1}(\sum_{j=1}^{i}x_j)^2)
$$

那么只需要用线段树维护区间和 $sum_{l,r}$，区间平方和 $sq_{l,r}$，修改累积的变化量的懒标记记为 $tag_1=k1,tag_2=\sum_{i=1}^{k1}x_i,tag_3=\sum_{i=1}^{k1}\sum_{j=1}^{i}x_j,tag_4=\sum_{i=1}^{k1}(\sum_{j=1}^{i}x_j)^2$

那么 $ans_{l,r}$ 更新就是
$$
ans_{l,r}=ans_{l,r}+tag_1 \times sq_{l,r}+2\times sum_{l,r} \times tag_3+(r-l+1)\times tag_4
$$

$sum_{l,r}$ 和 $sq_{l,r}$($sq_{l,r}$ 的式子和上面的求法类似)更新就是

$$
sq_{l,r} =sq_{l,r}+2\times tag_2\times sum_{l,r}+(r-l+1)\times tag_2^2\\
sum_{l,r}=sum_{l,r}+(r-l+1)\times tag_2\\
$$

记 $tag_{i,j}$ 表示第 $j$ 号节点的第 $i$ 类懒标记，记 $t$ 是 $e$ 的父亲，懒标记下传是
$$
tag_{3,e}=tag_{3,e}+tag_{1,t}\times tag_{2,e}+tag_{3,t}\\
tag_{4,e}=tag_{4,e}+tag_{1,t}\times tag_{2,e}^2+tag_{4,t}+2\times tag_{2,e} \times tag_{3,t}\\
tag_{1,e}=tag_{1,e}+tag_{1,t}\\
tag_{2,e}=tag_{2,e}+tag_{2,t}\\
$$
$tag_3$ 的更新图示如下
![](https://cdn.luogu.com.cn/upload/image_hosting/s5vdeff1.png)
$tag_4$ 同理再利用完全平方式可得。

这样就用线段树维护了 $ans_{l,r}=\sum_{i=1}^{k}\sum_{j=l}^{r}a_{j,i}^{2}$，所以最后只要将操作离线下来，每次操作后将对应询问解决就可以了，时间复杂度为 $O((n+m+q)\log n)$，具体细节看代码。
## 代码
```cpp
#include<iostream>
#include<vector>
using namespace std;
const long long MOD=1e9+7;
long long a[50010],n,m,q;
struct segment_tree{ 
	private:
	long long sqr[200010],sum[200010],ans[200010],tag[6][200010];//区间平方和，区间和，ans，懒标记
	void update(int n,int l,int r){//数据上传更新 
		sum[n]=(sum[n<<1]+sum[n<<1|1])%MOD;
		ans[n]=(ans[n<<1]+ans[n<<1|1])%MOD;
		sqr[n]=(sqr[n<<1]+sqr[n<<1|1])%MOD;
		return;
	}
	void build_(int n,int l,int r){//建树 
		tag[1][n]=tag[2][n]=tag[3][n]=tag[4][n]=0;
		if(l==r){
			sum[n]=a[l];
			ans[n]=sum[n]*sum[n]%MOD;
			sqr[n]=a[l]*a[l]%MOD;
			return;
		}
		int mid=(l+r)>>1;
		build_(n<<1,l,mid);
		build_(n<<1|1,mid+1,r);
		update(n,l,r);
		return;
	}
	void push_down(int n,int l,int r,long long mid){//懒标记下传，以及数据更新 
		tag[3][n<<1]=((tag[3][n<<1]+tag[3][n])%MOD+tag[2][n<<1]*tag[1][n]%MOD)%MOD;
		tag[4][n<<1]=(((tag[1][n]*tag[2][n<<1]%MOD*tag[2][n<<1]%MOD+tag[4][n<<1]%MOD)%MOD+tag[4][n]%MOD)%MOD+2*tag[2][n<<1]%MOD*tag[3][n]%MOD)%MOD;
		tag[1][n<<1]=(tag[1][n<<1]+tag[1][n])%MOD;
		tag[2][n<<1]=(tag[2][n<<1]+tag[2][n])%MOD;//四个tag更新，注意tag3,4依赖tag1,2,注意更新顺序
		ans[n<<1]=(((ans[n<<1]%MOD+tag[1][n]*sqr[n<<1]%MOD)%MOD+2*sum[n<<1]%MOD*(tag[3][n])%MOD)%MOD+(mid-l+1)*(tag[4][n])%MOD)%MOD;//上述ans更新
		sqr[n<<1]=((sqr[n<<1]%MOD+2*tag[2][n]%MOD*sum[n<<1]%MOD)%MOD+(mid-l+1)*(tag[2][n]*tag[2][n]%MOD)%MOD)%MOD;//区间平方和更新
		sum[n<<1]=(sum[n<<1]+(mid-l+1)*tag[2][n]%MOD)%MOD; //区间和更新
		//左儿子部分
		tag[3][n<<1|1]=((tag[3][n<<1|1]%MOD+tag[3][n]%MOD)%MOD+tag[2][n<<1|1]*tag[1][n]%MOD)%MOD;
		tag[4][n<<1|1]=(((tag[1][n]*tag[2][n<<1|1]%MOD*tag[2][n<<1|1]%MOD+tag[4][n<<1|1]%MOD)%MOD+tag[4][n]%MOD)%MOD+2*tag[2][n<<1|1]%MOD*tag[3][n]%MOD)%MOD;
		tag[1][n<<1|1]=(tag[1][n<<1|1]+tag[1][n])%MOD;
		tag[2][n<<1|1]=(tag[2][n<<1|1]+tag[2][n])%MOD;
		ans[n<<1|1]=(((ans[n<<1|1]%MOD+tag[1][n]*sqr[n<<1|1]%MOD)%MOD+2*sum[n<<1|1]%MOD*(tag[3][n])%MOD)%MOD+(r-mid)*(tag[4][n])%MOD)%MOD;
		sqr[n<<1|1]=((sqr[n<<1|1]+2*tag[2][n]%MOD*sum[n<<1|1]%MOD)%MOD+(r-mid)*(tag[2][n]*tag[2][n]%MOD)%MOD)%MOD;
		sum[n<<1|1]=(sum[n<<1|1]+(r-mid)*tag[2][n]%MOD)%MOD;//右儿子部分 
		
		tag[1][n]=tag[2][n]=tag[3][n]=tag[4][n]=0;//清除标记 
		return; 
	}
	
	void modify_(int n,int l,int r,int L,int R,long long P){//修改 
		if(L<=l&&r<=R){
			ans[n]=(((ans[n]+sqr[n])%MOD+2*sum[n]%MOD*P%MOD)%MOD+(r-l+1)*(P*P%MOD)%MOD)%MOD;
			sqr[n]=((sqr[n]+2*P%MOD*sum[n]%MOD)%MOD+(r-l+1)*(P*P%MOD)%MOD)%MOD;
			sum[n]=(sum[n]+(r-l+1)*P%MOD)%MOD;
			tag[3][n]=((tag[3][n]+P)%MOD+tag[2][n])%MOD;
			tag[4][n]=((tag[2][n]*tag[2][n]%MOD+tag[4][n])%MOD+P*P%MOD+2*tag[2][n]%MOD*P%MOD)%MOD;
			tag[2][n]=(tag[2][n]+P)%MOD;
			tag[1][n]=(tag[1][n]+1)%MOD;//更新当前区间这部分只要看成tag1=1,tag2=P,tag3=P,tag4=P^2就可以了 
			return;
		}
		int mid=(l+r)>>1;
		push_down(n,l,r,mid);
		if(mid>=L)   modify_(n<<1,l,mid,L,R,P);
		if(mid+1<=R) modify_(n<<1|1,mid+1,r,L,R,P);
		update(n,l,r);
		return;
	}
	long long query_(int n,int l,int r,int L,int R){//查看区间【L，R】的ans 
		if(L<=l&&r<=R){
			return ans[n];
		}
		int mid=(l+r)>>1;
		push_down(n,l,r,mid);
		long long ad=0;
		if(L<=mid)    ad+=query_(n<<1,l,mid,L,R);
		if(R>=mid+1)  ad+=query_(n<<1|1,mid+1,r,L,R);
		return ad;
	}
	public:
	void build(){
		build_(1,1,n);
		return;
	}
	void modify(int l,int r,long long p){
		if(l>r) return;
		modify_(1,1,n,l,r,p);
		return;
	}
	long long query(int l,int r){
		return query_(1,1,n,l,r);
	}
}tool;
struct opt{
	int l,r,x;
}stu[50010];//操作 
struct query{
	int l,r,num;
};//询问 
vector<query> st[50010],en[50010];
long long ans[50010];
query P(int l,int r,int num){
	query temp;
	temp.l=l;
	temp.r=r;
	temp.num=num;
	return temp;
}
int main(){
	cin>>n>>m>>q;
	for(int i=1;i<=n;i++){
		cin>>a[i];
		a[i]=(a[i]+MOD)%MOD; //注意负数 
	}
	tool.build();
	for(int i=1;i<=m;i++){
		cin>>stu[i].l>>stu[i].r>>stu[i].x;
		stu[i].x=(stu[i].x+MOD)%MOD;//注意负数 
	}
	for(int l,r,x,y,i=1;i<=q;i++){
		cin>>l>>r>>x>>y;
		st[x-1].push_back(P(l,r,i));//记录开头为x-1的询问 
		en[y].push_back(P(l,r,i));//记录结尾为y的询问 
	}
	for(int i=0;i<=m;i++){
		if(i!=0){
			tool.modify(stu[i].l,stu[i].r,stu[i].x);
			tool.modify(1,stu[i].l-1,0);
			tool.modify(stu[i].r+1,n,0);  
		}//操作一次 注意在这里未被操作的部分要被乘以2因为每次操作都要加一次，所以维护ans也要将它们再加一次区间平方和，就想当于做一次为零的操作 
		for(vector<query>::iterator iter=st[i].begin();iter!=st[i].end();iter++){
			query temp=*iter;
			ans[temp.num]-=tool.query(temp.l,temp.r); 
		}//将以其为开头前一个的话就减去这部分贡献 
		for(vector<query>::iterator iter=en[i].begin();iter!=en[i].end();iter++){
			query temp=*iter;
			ans[temp.num]=((ans[temp.num]+tool.query(temp.l,temp.r))%MOD+MOD)%MOD;
		}//以其为结尾就加上（差分） 
	}
	for(int i=1;i<=q;i++){
		cout<<ans[i]<<'\n';
	}
}
```
