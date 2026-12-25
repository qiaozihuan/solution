先考虑只有一条线段的情况，不难想到打一个翻转 tag 然后每次暴力让小的翻给大的，复杂度 $O(n)$。

考虑多条线段，显然一条一条处理，一个思路是维护颜色连续段，那么每次操作至多使得连续段数加一。考虑根号分治，若连续段数不超过 $\sqrt n$ 就暴力模拟，否则当前线段已经被操作了至少 $\sqrt n$ 次，这样的线段不超过 $\sqrt n$ 个，我们直接跑上面的暴力即可，复杂度 $O(n\sqrt n)$。

（上文视 $n,m$ 同阶。）

```cpp
const int N=5e5+5,M=1.2e5+5;

int n,m,B=750;
struct op{int t,p,l,id;}ns[M];
int res[N];
vec<pii> v;int ans;

int lb,rb,st,PD;
int a[N];

void INIT(){}
void MAIN(){
	read(n,m);
	rep(i,1,m)read(ns[i].t,ns[i].p,ns[i].l),ns[i].id=i;
	sort(ns+1,ns+1+m,[&](op a,op b){if(a.t!=b.t)return a.t<b.t;return a.id<b.id;});
	rep(i,1,m){
		if(i==1||ns[i].t!=ns[i-1].t){
			ans=1;vec<pii>().swap(v);v.pub(n,1);PD=0;st=0;
		}
		int p=ns[i].p,l=ns[i].l;
		if(v.size()<B){
			int pre=0,it=0;
			if(!l)--it;
			else for(;;++it)if((pre+=v[it].fir)>=l)break;
			int jt=pre==l?it+1:it;
			int ri=it>=0?l-(pre-v[it].fir):0,rj=jt<v.size()?pre+(jt!=it?v[jt].fir:0)-l:0;
			vec<pii> nv;
			while(it>=0||jt<v.size()){
				if(it==-1){
					nv.pub(rj,v[jt].sec);
					if(++jt<v.size())rj=v[jt].fir;
				}else if(jt==v.size()){
					nv.pub(ri,v[it].sec);
					if(--it>=0)ri=v[it].fir;
				}else{
					if(ri<=rj){
						nv.pub(ri,v[it].sec+v[jt].sec);chmax(ans,nv.back().sec);
						rj-=ri,ri=0;
						if(!ri)if(--it>=0)ri=v[it].fir;
						if(!rj)if(++jt<v.size())rj=v[jt].fir;
					}else{
						nv.pub(rj,v[it].sec+v[jt].sec);chmax(ans,nv.back().sec);
						ri-=rj,rj=0;
						if(!ri)if(--it>=0)ri=v[it].fir;
						if(!rj)if(++jt<v.size())rj=v[jt].fir;
					}
				}
			}
			if(p==2)reverse(nv.begin(),nv.end());
			v.swap(nv);
		}else{
			if(!PD){
				PD=1;
				lb=rb=0;
				for(auto [l,c]:v)rep(i,1,l)a[rb++]=c;
				st=0;
			}
			if(st){
				l=rb-l;
				if(l<=(lb+rb)/2){
					per(i,l-1,lb){
						int j=l-1+(l-i);
						a[j]+=a[i];chmax(ans,a[j]);
					}
					lb=l;
					if(p==1)st^=1;
				}else{
					repl(i,l,rb){
						int j=l-1-(i-l);
						a[j]+=a[i];chmax(ans,a[j]);
					}
					rb=l;
					if(p==2)st^=1;
				}
			}else{
				l=lb+l;
				if(l<=(lb+rb)/2){
					per(i,l-1,lb){
						int j=l-1+(l-i);
						a[j]+=a[i];chmax(ans,a[j]);
					}
					lb=l;
					if(p==2)st^=1;
				}else{
					repl(i,l,rb){
						int j=l-1-(i-l);
						a[j]+=a[i];chmax(ans,a[j]);
					}
					rb=l;
					if(p==1)st^=1;
				}
			}
		}res[ns[i].id]=ans;
	}
	rep(i,1,m)put(res[i]);
}
```
