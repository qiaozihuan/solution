[My Blog](https://nyac.cl)

高二老登 OI 复健，赛时这题得了整整零分。

若两个公司连接的用户互不相交，用并查集分别处理出加入某等级的边后有几对连通，用双指针遍历即可。具体方法是先全部加入公司 A 的边，然后加入公司 B 的边直到和 $\ge k$，记录答案，再删除公司 A 的边直到不满足条件，继续加入公司 B 的边，如此反复即可求出最小值。

现在我们考虑如果两个公司的用户有交叉会发生什么。似乎会有一些点对通过两个公司的线路都能相互连通，这样就被重复计算了。我们只需减去这部分。设 $(a,b)$ 表示一个点在 A 公司并查集中属于连通块 $a$，B 公司并查集中属于连通块 $b$，$(a,b)$ 相同的点构成集合 $S$，显然集合 $S$ 中的点都能互相到达。故新的连通点对数就是两图原来的连通点对数之和减去 $C_{|S|}^2$。

$(a,b)$ 可以使用 map 存储，但由于它需要动态维护，因此不能采用先前预处理出并查集 B 再撤销的方法，我们需要维护可撤销的并查集。此时无法使用路径压缩，因此需要启发式合并优化。并查集 A 不断加边，并查集 B 加完边后撤销即可。具体实现看代码注释。

时间复杂度 $O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
int n,a,b,k,fa1[N],fa2[N],siz1[N],siz2[N],ini[N];
int sum1,sum2,sum3,s1[N],s2[N],top;
bool typ[N];
map<int,int> cnt[N];//维护(a,b)
vector<int> p[N],s3[N];//并查集撤销用到s1,s2,s3
//s3记录合并前子树上的点，便于还原
struct qwq{int u,v,l;}p1[N],p2[N];
bool cmp(qwq a,qwq b){return a.l<b.l;}
int calc(int x){return x*(x-1)/2;}
int find1(int x){return (fa1[x]==x)?x:find1(fa1[x]);}
int find2(int x){return (fa2[x]==x)?x:find2(fa2[x]);}
bool merge1(int x,int y){
	int fx=find1(x),fy=find1(y);
	if(fx==fy) return 0;
	if(siz1[fx]>siz1[fy]) swap(fx,fy);
	sum1-=calc(siz1[fx])+calc(siz1[fy])-calc(siz1[fx]+siz1[fy]);//大小变大了，贡献也要更新
	for(auto t:p[fx]) p[fy].push_back(t);
	fa1[fx]=fy,siz1[fy]+=siz1[fx];
	top++;
	s1[top]=fx,s2[top]=fy,s3[top]=p[fx];
  记录合并操作
	return 1;
}
void merge2(int x,int y){
	int fx=find2(x),fy=find2(y);
	if(fx==fy) return;
	if(siz2[fx]>siz2[fy]) swap(fx,fy);
	sum2-=calc(siz2[fx])+calc(siz2[fy])-calc(siz2[fx]+siz2[fy]);
	for(auto t:cnt[fx]){
		int x=t.first,y=t.second;
		sum3-=calc(y)+calc(cnt[fy][x]);
		cnt[fy][x]+=y;//更新重复的点对和重复的贡献
		sum3+=calc(cnt[fy][x]);
	}
	fa2[fx]=fy,siz2[fy]+=siz2[fx];
}
void separate(){//撤销合并操作
	for(auto t:s3[top]){
		sum3-=calc(cnt[find2(t)][s2[top]]);
		cnt[find2(t)][s2[top]]--;
		sum3+=calc(cnt[find2(t)][s2[top]]);
		sum3-=calc(cnt[find2(t)][s1[top]]);
		cnt[find2(t)][s1[top]]++;//原来小块中的点属于大块，重新放回小块，更新贡献
		sum3+=calc(cnt[find2(t)][s1[top]]);
	}
	sum1-=calc(siz1[s2[top]])-calc(siz1[s1[top]])-calc(siz1[s2[top]]-siz1[s1[top]]);
	fa1[s1[top]]=s1[top],fa1[s2[top]]=s2[top];
	siz1[s2[top]]-=siz1[s1[top]];//更新根和大小
	top--;
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);cout.tie(0);
	freopen("phoneplans.in","r",stdin);
	freopen("phoneplans.out","w",stdout);
	cin>>n>>a>>b>>k;
	for(int i=1;i<=a;i++) cin>>p1[i].u>>p1[i].v>>p1[i].l;
	for(int i=1;i<=b;i++) cin>>p2[i].u>>p2[i].v>>p2[i].l;
	sort(p2+1,p2+b+1,cmp);sort(p1+1,p1+a+1,cmp);
	for(int i=1;i<=n;i++) fa1[i]=i,siz1[i]=1,sum1+=calc(1),p[i].push_back(i);
	for(int i=1;i<=a;i++) typ[i]=merge1(p1[i].u,p1[i].v);//记录是否需要撤销
	for(int i=1;i<=n;i++) ini[i]=find1(i);
	for(int i=1;i<=n;i++) fa2[i]=i,siz2[i]=1,sum2+=calc(1),cnt[i][ini[i]]=1,sum3+=calc(1);//ini记录的是在并查集一中的联通块编号
	int ans=1e18;
	for(int i=a,j=0;i>=0;i--){
		while(j<b&&sum1+sum2-sum3<k){
			j++;
			merge2(p2[j].u,p2[j].v);
		}//双指针
		if(sum1+sum2-sum3>=k) ans=min(ans,p1[i].l+p2[j].l);
		if(typ[i]) separate();//当时合并了才需要撤销
	}
	if(ans!=1e18) cout<<ans;
	else cout<<"-1";
	return 0;
}
//句子末尾应添加句号，且全文使用的句号应一致。
```
