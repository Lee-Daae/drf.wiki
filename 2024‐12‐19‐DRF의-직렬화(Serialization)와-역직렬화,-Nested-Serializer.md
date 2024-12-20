# Django REST Framework의 직렬화(Serialization)와 역직렬화(Deserialization) 

## 1. 개념

### 직렬화(Serialization)
- 메모리 상의 객체를 외부 저장/전송 가능한 형태로 변환
- Python/Django 객체 → Dictionary → JSON/bytes
- 주로 READ 작업(GET 메소드)에서 사용

### 역직렬화(Deserialization)
- 외부 데이터를 메모리 상의 객체로 변환
- JSON/bytes → Dictionary → Python/Django 객체
- 주로 WRITE 작업(POST, PUT, PATCH 메소드)에서 사용

## 2. Serializer와 ModelSerializer

### Serializer 특징
- Form과 유사한 검증(validation) 기능 제공
- Model과 유사한 데이터 변환 기능 제공
- JSON 형식 지원 (number, string, object, list, null)

## 3. 직렬화와 역직렬화 코드

### 직렬화 코드 (Read Operation)
```python
class PostRetrieveAPIView(RetrieveAPIView):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

    def retrieve(self, request, *args, **kwargs):
        instance = self.get_object()
        serializer = self.get_serializer(instance)
        return Response(serializer.data)
```

### 역직렬화 코드 (Write Operation)
```python
class PostCreateAPIView(CreateAPIView):
    queryset = Post.objects.all()
    serializer_class = PostSerializer

    def create(self, request, *args, **kwargs):
        serializer = self.get_serializer(data=request.data)
        serializer.is_valid(raise_exception=True)
        self.perform_create(serializer)
        return Response(serializer.data)
```

## 4. Serializer

### Nested Serializer 
```python
class CategorySerializer(serializers.ModelSerializer):
    class Meta:
        model = Category
        fields = ['name']

class PostSerializer(serializers.ModelSerializer):
    category = CategorySerializer()
    
    class Meta:
        model = Post
        fields = ['id', 'title', 'category']

# ListField 사용
class CateTagSerializer(serializers.Serializer):
    cateList = serializers.ListField(child=serializers.CharField())
    tagList = serializers.ListField(child=serializers.CharField())
```

## 5. Like API 구현

### PATCH 방식
```python
class PostLikeAPIView(UpdateAPIView):
    queryset = Post.objects.all()
    serializer_class = PostLikeSerializer

    def update(self, request, *args, **kwargs):
        instance = self.get_object()
        data = {'like': instance.like + 1}
        serializer = self.get_serializer(instance, data=data, partial=True)
        serializer.is_valid(raise_exception=True)
        self.perform_update(serializer)
        return Response(data['like'])
```

### GET 방식
```python
class PostLikeAPIView(UpdateAPIView):
    queryset = Post.objects.all()

    def get(self, request, *args, **kwargs):
        instance = self.get_object()
        instance.like += 1 
        instance.save()
        return Response(instance.like)
```

## 참고
1. 역직렬화 시 항상 데이터 검증(is_valid()) 필요
2. many=True 옵션은 리스트 형태의 데이터 처리 시 사용
3. write operation에서 validated_data 사용