# DRF(Django REST Framework)의 Router와 ViewSet

## Router

### 구현
Router는 URL 패턴을 자동으로 생성

```python
# urls.py
router = routers.DefaultRouter()
router.register(r'users', UserViewSet)

urlpatterns = [
    path('api/', include(router.urls)),
]
```

### DefaultRouter vs SimpleRouter
- DefaultRouter의 추가 기능:
  - API Root 페이지 제공 (api2/)
  - format suffix (.json, .api)
  - 포맷 매개변수 (?format=json)

## ViewSet과 Generic Views 비교

### ViewSet 방식
```python
class PostViewSet(viewsets.ModelViewSet):
    queryset = Post.objects.all()
    serializer_class = PostSerializer
```
- 하나의 클래스로 CRUD 작업 모두 처리
- URL 자동 라우팅
- ModelViewSet은 다음 기능들을 포함:
  - CreateModelMixin
  - RetrieveModelMixin
  - UpdateModelMixin
  - DestroyModelMixin
  - ListModelMixin

### Generic Views 방식
```python
class PostListAPIView(ListAPIView):
    queryset = Post.objects.all()
    serializer_class = PostListSerializer

class PostRetrieveAPIView(RetrieveAPIView):
    queryset = Post.objects.all()
    serializer_class = PostRetrieveSerializer
```
- 각 작업별로 별도의 뷰 클래스 필요
- URL 수동 설정
- 더 세밀한 제어 가능

### ListAPIView vs RetrieveAPIView
- ListAPIView: 여러 객체 직렬화 (many=True)
- RetrieveAPIView: 단일 객체 직렬화 (many=False)

## Serializer 수정

### 다른 응답 구조를 위한 Serializer 분리
```python
class PostListSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ['id', 'title', 'image', 'like', 'category']

class PostRetrieveSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        exclude = ['create_dt']
```

### 좋아요 기능 구현
```python
class PostLikeAPIView(UpdateAPIView):
    queryset = Post.objects.all()
    serializer_class = PostLikeSerializer
    
    def patch(self, request, *args, **kwargs):
        instance = self.get_object()
        data = {'like': instance.like + 1}
        serializer = self.get_serializer(instance, data=data, partial=True)
        serializer.is_valid(raise_exception=True)
        self.perform_update(serializer)
        return Response(serializer.data)

class PostLikeSerializer(serializers.ModelSerializer):
    class Meta:
        model = Post
        fields = ['like']
```

## API 
- GET /api2/post/ : 게시글 목록
- GET /api2/post/<int:pk>/ : 게시글 상세
- POST /api2/comment/ : 댓글 생성
- PATCH /api2/post/<int:pk>/like/ : 좋아요 증가

## 참고
1. UpdateAPIView는 PUT과 PATCH 메서드만 지원
2. CreateAPIView는 POST 메서드만 지원
3. PUT은 전체 데이터 필요, PATCH는 부분 업데이트 가능