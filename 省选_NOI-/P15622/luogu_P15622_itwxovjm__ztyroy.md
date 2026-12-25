场切了，遂写题解。

考虑 $O(n^2)$ 暴力怎么打。

枚举 $l$，从小到大依次枚举 $r$，同时维护区间内每种数的出现次数，若该区间仅存在一个最大值，则最大值是该区间的唯一众数。
::::info[$O(n^2)$]
```cpp
int n,a[100005],num[4],ans[4];
signed main(){
	read(n);rep(i,1,n)read(a[i]);
	rep(i,1,n){
		rep(j,0,3)num[j]=0;
		rep(j,i,n){++num[a[j]];
			if(num[0]>num[1]&&num[0]>num[2]&&num[0]>num[3])ans[0]=max(ans[0],j-i+1);
			if(num[1]>num[0]&&num[1]>num[2]&&num[1]>num[3])ans[1]=max(ans[1],j-i+1);
			if(num[2]>num[0]&&num[2]>num[1]&&num[2]>num[3])ans[2]=max(ans[2],j-i+1);
			if(num[3]>num[0]&&num[3]>num[1]&&num[3]>num[2])ans[3]=max(ans[3],j-i+1);
		}
	}
	rep(i,0,3)print(ans[i]),putchar(' ');
	made_by_ztyroy
}
```
::::
令 $num_{i,j}$ 表示 $i$ 在前 $j$ 个数中出现的次数。

下面用 $x=0$ 来举例：
- 显然我们要求的是以下这个式子 $\max_{i=1}^n\max_{j=1}^{i-1}(i-j) \times [(num_{0,i}-num_{0,j}>num_{1,i}-num_{1,j})\wedge(num_{0,i}-num_{0,j}>num_{2,i}-num_{2,j})\wedge(num_{0,i}-num_{0,j}>num_{3,i}-num_{3,j})]$，整理可得 $\max_{i=1}^n\max_{j=1}^{i-1}(i-j) \times [(num_{0,i}-num_{1,i}>num_{0,j}-num_{1,j})\wedge(num_{0,i}-num_{2,i}>num_{0,j}-num_{2,j})\wedge(num_{0,i}-num_{3,i}>num_{0,j}-num_{3,j})]$，设 $s_{j,i}=num_{0,i}-num_{j+1,i}$，则有 $\max_{i=1}^n\max_{j=1}^{i-1}(i-j) \times [(s_{0,i}>s_{0,j})\wedge(s_{1,i}>s_{1,j})\wedge(s_{2,i}>s_{2,j})]$，这显然是个三维偏序，考虑 cdq 分治后用线段树维护值即可。

这题还有个细节就是要求**严格大于**，所以 cdq 分治中左右两边 $s$ 数组值相同的不能转移，要特判掉。

时间复杂度 $O(n \log ^2 n)$。

::::info[$O(n \log ^2 n)$]
```cpp
struct Segment_Tree{
	int l,r,mx;
}p[400005];
struct node{
	int id,ans,num[3],pl;
}pp[100005];
int n,a[100005],num[4][100005],ans,id[3],cnt;
vector<int>inc;
constexpr int inf=1e18;
bool cmp_fir(node fir,node sec){return fir.num[0]<sec.num[0];}
bool cmp_sec(node fir,node sec){return fir.num[1]<sec.num[1];}
int get_id(int now){
	return distance(inc.begin(),lower_bound(inc.begin()+1,inc.end(),now));
}
void push_up(int now){
	p[now].mx=max(p[now*2].mx,p[now*2+1].mx);
}
void build(int l,int r,int now){
	p[now].l=l,p[now].r=r,p[now].mx=-inf;
	if(l==r)return ;
	build(l,((l+r)>>1),now*2),build(((l+r)>>1)+1,r,now*2+1);
}
void update(int l,int now,int num){
	if(p[now].l==p[now].r){p[now].mx=max(p[now].mx,num);return ;}
	if(((p[now].l+p[now].r)>>1)>=l)update(l,now*2,num);
	else update(l,now*2+1,num);
	push_up(now);
}
void clear(int l,int now){
	if(p[now].l==p[now].r){p[now].mx=-inf;return ;}
	if(((p[now].l+p[now].r)>>1)>=l)clear(l,now*2);
	else clear(l,now*2+1);
	push_up(now);
}
int get_mx(int l,int r,int now){
	if(l>r)return -inf;
	if(l<=p[now].l&&p[now].r<=r)return p[now].mx;
	int res=-inf;
	if(((p[now].l+p[now].r)>>1)>=l)res=max(res,get_mx(l,r,now*2));
	if(((p[now].l+p[now].r)>>1)<r)res=max(res,get_mx(l,r,now*2+1));
	return res;
}
void cdq(int l,int r){
	if(pp[l].num[0]==pp[r].num[0])return ;
	int mid=((l+r)>>1),diml=mid,dimr=mid+1;
	while(diml>=l&&pp[diml].num[0]==pp[mid+1].num[0])--diml;
	while(dimr<=r&&pp[dimr].num[0]==pp[mid].num[0])++dimr;
	if(diml>=l)sort(pp+l,pp+diml+1,cmp_sec);
	if(mid+1<=dimr-1)sort(pp+mid+1,pp+dimr,cmp_sec);
	if(dimr<=r)sort(pp+dimr,pp+r+1,cmp_sec);
	int pos=l;
	fep(i,mid+1,dimr){
		for(;pos<=diml&&pp[i].num[1]>pp[pos].num[1];++pos)update(pp[pos].pl,1,-pp[pos].id);
		pp[i].ans=max(pp[i].ans,pp[i].id+get_mx(1,pp[i].pl-1,1));
	}
	fep(i,l,pos)clear(pp[i].pl,1);
	sort(pp+l,pp+mid+1,cmp_sec);
	pos=l;
	rep(i,dimr,r){
		for(;pos<=mid&&pp[i].num[1]>pp[pos].num[1];++pos)update(pp[pos].pl,1,-pp[pos].id);
		int res=get_mx(1,pp[i].pl-1,1);
		if(res!=-inf)pp[i].ans=max(pp[i].ans,pp[i].id+res);
	}
	fep(i,l,pos)clear(pp[i].pl,1);
	sort(pp+l,pp+mid+1,cmp_fir),cdq(l,mid);
	sort(pp+mid+1,pp+r+1,cmp_fir),cdq(mid+1,r);
}
signed main(){
	read(n);rep(i,1,n)read(a[i]);
	rep(i,1,n){
		rep(j,0,3)num[j][i]=num[j][i-1];
		++num[a[i]][i];
	}
	rep(j,0,3){
		if(j==0)id[0]=1,id[1]=2,id[2]=3;
		if(j==1)id[0]=0,id[1]=2,id[2]=3;
		if(j==2)id[0]=0,id[1]=1,id[2]=3;
		if(j==3)id[0]=0,id[1]=1,id[2]=2;
		rep(i,1,n){
			pp[i].id=i,pp[i].ans=0;
			rep(k,0,2)pp[i].num[k]=num[j][i]-num[id[k]][i];
			if(pp[i].num[0]>0&&pp[i].num[1]>0&&pp[i].num[2]>0)pp[i].ans=i;
		}
		vector<int>().swap(inc),cnt=0,inc.emplace_back(0);
		rep(i,1,n)inc.emplace_back(pp[i].num[2]);
		sort(inc.begin()+1,inc.end()),cnt=inc.size()-1,build(1,cnt,1);
		rep(i,1,n)pp[i].pl=get_id(pp[i].num[2]);
		sort(pp+1,pp+n+1,cmp_fir);
		cdq(1,n);
		ans=0;
		rep(i,1,n)ans=max(ans,pp[i].ans);
		print(ans),putchar(' ');
	}
	made_by_ztyroy
}
```
::::
