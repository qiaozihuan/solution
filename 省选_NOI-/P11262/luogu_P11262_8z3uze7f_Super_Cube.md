# Solution

超级唐氏做法。

两个区间相似的条件可以转化为把这两个区间内的所有数分别放入两个桶中，这两个桶有且仅有两个位置不同，且其中一个位置的值只相差 $1$。

如何取出一个区间对应的桶？主席树板子。

找到最左边的不同位置？对主席树维护的桶打哈希，在主席树上二分。找最右边的不同位置同理。

如果这两个位置相等那不符合条件。如果找不到也不符合条件。找到这两个位置之后，判断这两个位置间的哈希值是否相等，如果不等说明存在第三个不同位置，还是不合法。

现在只用随便选一个位置判断两个桶中该位置的值是否相差 $1$ 即可。

# Code

```cpp
#include<bits/stdc++.h>
typedef unsigned long long ull;
const int inf=1e9;
std::mt19937_64 rnd(time(0));
struct segment{
	int lc,rc;
	int cnt;ull hash;
}t[3200005];
int root[100005],idx;
void add(int&p,int q,int L,int R,int x,ull y){
	t[p=++idx]=t[q];
	++t[p].cnt;t[p].hash+=y;
	if(L==R)return;
	int mid=L+R>>1;
	if(x<=mid)add(t[p].lc,t[q].lc,L,mid,x,y);
	else add(t[p].rc,t[q].rc,mid+1,R,x,y);
}
ull ask(int p,int q,int L,int R,int x){
	if(L==R)return t[p].hash-t[q].hash;
	int mid=L+R>>1;
	if(x<=mid)return ask(t[p].lc,t[q].lc,L,mid,x);
	return t[t[p].lc].hash-t[t[q].lc].hash+ask(t[p].rc,t[q].rc,mid+1,R,x);
}
int getL(int p1,int q1,int p2,int q2,int L,int R){
	if(L==R)return t[p1].hash-t[q1].hash==t[p2].hash-t[q2].hash?-1:L;
	int mid=L+R>>1;
	if(t[t[p1].lc].hash-t[t[q1].lc].hash!=t[t[p2].lc].hash-t[t[q2].lc].hash)return getL(t[p1].lc,t[q1].lc,t[p2].lc,t[q2].lc,L,mid);
	return getL(t[p1].rc,t[q1].rc,t[p2].rc,t[q2].rc,mid+1,R);
}
int getR(int p1,int q1,int p2,int q2,int L,int R){
	if(L==R)return t[p1].hash-t[q1].hash==t[p2].hash-t[q2].hash?-1:L;
	int mid=L+R>>1;
	if(t[t[p1].rc].hash-t[t[q1].rc].hash!=t[t[p2].rc].hash-t[t[q2].rc].hash)return getR(t[p1].rc,t[q1].rc,t[p2].rc,t[q2].rc,mid+1,R);
	return getR(t[p1].lc,t[q1].lc,t[p2].lc,t[q2].lc,L,mid);
}
int at(int p,int q,int L,int R,int x){
	if(L==R)return t[p].cnt-t[q].cnt;
	int mid=L+R>>1;
	if(x<=mid)return at(t[p].lc,t[q].lc,L,mid,x);
	return at(t[p].rc,t[q].rc,mid+1,R,x);
}
std::map<int,ull>mp;
int n,m;
int main(){
	std::ios_base::sync_with_stdio(false);
	std::cin.tie(0);std::cout.tie(0);
	std::cin>>n>>m;
	for(int i=1,x;i<=n;++i){
		std::cin>>x;
		if(!mp.count(x))mp[x]=rnd();
		add(root[i],root[i-1],0,inf,x,mp[x]);
	}
	for(int l1,r1,l2,r2;m--;){
		std::cin>>l1>>r1>>l2>>r2;
		int L=getL(root[r1],root[l1-1],root[r2],root[l2-1],0,inf);
		if(L==-1){
			std::cout<<"NE\n";
			continue;
		}
		int R=getR(root[r1],root[l1-1],root[r2],root[l2-1],0,inf);
		if(R==L){
			std::cout<<"NE\n";
			continue;
		}
		if(ask(root[r1],root[l1-1],0,inf,R-1)-ask(root[r1],root[l1-1],0,inf,L)!=ask(root[r2],root[l2-1],0,inf,R-1)-ask(root[r2],root[l2-1],0,inf,L)){
			std::cout<<"NE\n";
			continue;
		}
		std::cout<<(std::abs(at(root[r1],root[l1-1],0,inf,L)-at(root[r2],root[l2-1],0,inf,L))==1?"DA":"NE")<<'\n';
	}
	return 0;
}
```
