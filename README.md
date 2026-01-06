如何构建 通用化AI人工智能数据标注平台 创建边界框、多边形、分类、关键点、文本标签等 支持文本、图像、音频、视频等多种数据类型的标注，适用于自然语言处理、图像识别、语音识别等多种应用场景
@[toc]

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/47d3e3227ed1426c9fa85c953ab422ce.png)
如何使用Python和Flask构建一个基本的数据标注平台。这个示例主要关注于图像标注功能，但可以扩展到支持其他数据类型。
![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/d40374fd7f4a49bd88c4a6e2577025b1.png)


### 1. 环境准备
确保安装了必要的库：
```bash
pip install flask
```

### 2. 后端代码（app.py）
```python
from flask import Flask, render_template, request, jsonify
import os

app = Flask(__name__)

# 假设图片存储在static/images目录下
IMAGE_DIR = 'static/images'
images = [f for f in os.listdir(IMAGE_DIR) if f.endswith('.jpg') or f.endswith('.png')]

@app.route('/')
def index():
    return render_template('index.html', images=images)

@app.route('/annotate', methods=['POST'])
def annotate():
    data = request.json
    image_name = data.get('image')
    annotations = data.get('annotations')

    # 这里可以将标注数据保存到数据库或文件中
    print(f"Annotations for {image_name}: {annotations}")

    return jsonify({"status": "success"})

if __name__ == '__main__':
    app.run(debug=True)
```

### 3. 前端代码（templates/index.html）
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>AI Data Annotation Platform</title>
    <style>
        .image-container {
            display: flex;
            flex-wrap: wrap;
        }
        .image-item {
            margin: 10px;
            position: relative;
        }
        .annotation-box {
            border: 2px solid red;
            position: absolute;
        }
    </style>
</head>
<body>
    <h1>Image Annotation</h1>
    <div class="image-container">
        {% for image in images %}
        <div class="image-item" id="{{ image }}">
            <img src="{{ url_for('static', filename='images/' + image) }}" alt="{{ image }}" width="300">
        </div>
        {% endfor %}
    </div>

    <script>
        const images = document.querySelectorAll('.image-item');
        let currentImage = null;

        images.forEach(image => {
            image.addEventListener('click', () => {
                if (currentImage) {
                    currentImage.style.border = '';
                }
                image.style.border = '2px solid blue';
                currentImage = image;
            });
        });

        document.addEventListener('mousedown', e => {
            if (!currentImage) return;

            const rect = currentImage.getBoundingClientRect();
            const startX = e.clientX - rect.left;
            const startY = e.clientY - rect.top;

            const annotationBox = document.createElement('div');
            annotationBox.classList.add('annotation-box');
            annotationBox.style.left = `${startX}px`;
            annotationBox.style.top = `${startY}px`;
            currentImage.appendChild(annotationBox);

            document.addEventListener('mousemove', onMouseMove);
            document.addEventListener('mouseup', onMouseUp);

            function onMouseMove(e) {
                const endX = e.clientX - rect.left;
                const endY = e.clientY - rect.top;
                annotationBox.style.width = `${endX - startX}px`;
                annotationBox.style.height = `${endY - startY}px`;
            }

            function onMouseUp() {
                document.removeEventListener('mousemove', onMouseMove);
                document.removeEventListener('mouseup', onMouseUp);

                const boxRect = annotationBox.getBoundingClientRect();
                const annotationData = {
                    image: currentImage.id,
                    annotations: [
                        {
                            x: boxRect.left - rect.left,
                            y: boxRect.top - rect.top,
                            width: boxRect.width,
                            height: boxRect.height
                        }
                    ]
                };

                fetch('/annotate', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(annotationData)
                }).then(response => response.json())
                  .then(data => console.log(data))
                  .catch(error => console.error('Error:', error));
            }
        });
    </script>
</body>
</html>
```

### 4. 静态资源（static/images）
将需要标注的图片放置在`static/images`目录下。

### 5. 运行应用
```bash
python app.py
```

![在这里插入图片描述](https://i-blog.csdnimg.cn/direct/0207dcbb784548b4b9cf4cebed24b689.png)
1


### 1. 环境准备
确保安装了必要的库：
```bash
pip install flask flask-sqlalchemy flask-login flask-wtf
npm install react react-dom react-scripts
```

### 2. 后端代码（app.py）
```python
from flask import Flask, render_template, request, jsonify, redirect, url_for
from flask_sqlalchemy import SQLAlchemy
from flask_login import LoginManager, UserMixin, login_user, login_required, logout_user, current_user
from flask_wtf import FlaskForm
from wtforms import StringField, PasswordField, SubmitField
from wtforms.validators import DataRequired, Length, Email, EqualTo
import os

app = Flask(__name__)
app.config['SECRET_KEY'] = 'your_secret_key'
app.config['SQLALCHEMY_DATABASE_URI'] = 'sqlite:///site.db'
db = SQLAlchemy(app)
login_manager = LoginManager(app)
login_manager.login_view = 'login'

class User(UserMixin, db.Model):
    id = db.Column(db.Integer, primary_key=True)
    username = db.Column(db.String(20), unique=True, nullable=False)
    email = db.Column(db.String(120), unique=True, nullable=False)
    password = db.Column(db.String(60), nullable=False)

class Image(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    filename = db.Column(db.String(100), nullable=False)
    user_id = db.Column(db.Integer, db.ForeignKey('user.id'), nullable=False)
    annotations = db.relationship('Annotation', backref='image', lazy=True)

class Annotation(db.Model):
    id = db.Column(db.Integer, primary_key=True)
    x = db.Column(db.Float, nullable=False)
    y = db.Column(db.Float, nullable=False)
    width = db.Column(db.Float, nullable=False)
    height = db.Column(db.Float, nullable=False)
    image_id = db.Column(db.Integer, db.ForeignKey('image.id'), nullable=False)

@login_manager.user_loader
def load_user(user_id):
    return User.query.get(int(user_id))

class RegistrationForm(FlaskForm):
    username = StringField('Username', validators=[DataRequired(), Length(min=2, max=20)])
    email = StringField('Email', validators=[DataRequired(), Email()])
    password = PasswordField('Password', validators=[DataRequired()])
    confirm_password = PasswordField('Confirm Password', validators=[DataRequired(), EqualTo('password')])
    submit = SubmitField('Sign Up')

class LoginForm(FlaskForm):
    email = StringField('Email', validators=[DataRequired(), Email()])
    password = PasswordField('Password', validators=[DataRequired()])
    submit = SubmitField('Login')

@app.route('/')
def home():
    return render_template('home.html')

@app.route('/register', methods=['GET', 'POST'])
def register():
    form = RegistrationForm()
    if form.validate_on_submit():
        user = User(username=form.username.data, email=form.email.data, password=form.password.data)
        db.session.add(user)
        db.session.commit()
        login_user(user)
        return redirect(url_for('dashboard'))
    return render_template('register.html', form=form)

@app.route('/login', methods=['GET', 'POST'])
def login():
    form = LoginForm()
    if form.validate_on_submit():
        user = User.query.filter_by(email=form.email.data).first()
        if user and user.password == form.password.data:
            login_user(user)
            return redirect(url_for('dashboard'))
    return render_template('login.html', form=form)

@app.route('/logout')
@login_required
def logout():
    logout_user()
    return redirect(url_for('home'))

@app.route('/dashboard')
@login_required
def dashboard():
    images = Image.query.filter_by(user_id=current_user.id).all()
    return render_template('dashboard.html', images=images)

@app.route('/upload', methods=['POST'])
@login_required
def upload():
    if 'file' not in request.files:
        return jsonify({'error': 'No file part'})
    file = request.files['file']
    if file.filename == '':
        return jsonify({'error': 'No selected file'})
    if file:
        filename = file.filename
        file.save(os.path.join('static/images', filename))
        image = Image(filename=filename, user_id=current_user.id)
        db.session.add(image)
        db.session.commit()
        return jsonify({'success': 'File uploaded successfully'})

@app.route('/annotate', methods=['POST'])
@login_required
def annotate():
    data = request.json
    image_id = data.get('image_id')
    annotations = data.get('annotations')

    for annotation in annotations:
        ann = Annotation(x=annotation['x'], y=annotation['y'], width=annotation['width'], height=annotation['height'], image_id=image_id)
        db.session.add(ann)
    db.session.commit()

    return jsonify({"status": "success"})

@app.route('/images')
@login_required
def get_images():
    images = Image.query.filter_by(user_id=current_user.id).all()
    return jsonify([{'id': image.id, 'filename': image.filename} for image in images])

if __name__ == '__main__':
    db.create_all()
    app.run(debug=True)
```

### 3. 前端代码（templates/home.html）
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>AI Data Annotation Platform</title>
</head>
<body>
    <h1>Welcome to the AI Data Annotation Platform</h1>
    <a href="{{ url_for('register') }}">Register</a> | <a href="{{ url_for('login') }}">Login</a>
</body>
</html>
```

### 4. 前端代码（templates/register.html）
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Register</title>
</head>
<body>
    <h1>Register</h1>
    <form method="POST">
        {{ form.hidden_tag() }}
        <p>
            {{ form.username.label }}<br>
            {{ form.username(size=32) }}
        </p>
        <p>
            {{ form.email.label }}<br>
            {{ form.email(size=32) }}
        </p>
        <p>
            {{ form.password.label }}<br>
            {{ form.password(size=32) }}
        </p>
        <p>
            {{ form.confirm_password.label }}<br>
            {{ form.confirm_password(size=32) }}
        </p>
        <p>{{ form.submit() }}</p>
    </form>
</body>
</html>
```

### 5. 前端代码（templates/login.html）
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Login</title>
</head>
<body>
    <h1>Login</h1>
    <form method="POST">
        {{ form.hidden_tag() }}
        <p>
            {{ form.email.label }}<br>
            {{ form.email(size=32) }}
        </p>
        <p>
            {{ form.password.label }}<br>
            {{ form.password(size=32) }}
        </p>
        <p>{{ form.submit() }}</p>
    </form>
</body>
</html>
```

### 6. 前端代码（templates/dashboard.html）
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Dashboard</title>
    <style>
        .image-container {
            display: flex;
            flex-wrap: wrap;
        }
        .image-item {
            margin: 10px;
            position: relative;
        }
        .annotation-box {
            border: 2px solid red;
            position: absolute;
        }
    </style>
</head>
<body>
    <h1>Dashboard</h1>
    <a href="{{ url_for('logout') }}">Logout</a>
    <div>
        <input type="file" id="imageUpload" accept="image/*">
        <button onclick="uploadImage()">Upload Image</button>
    </div>
    <div class="image-container" id="imageContainer">
        {% for image in images %}
        <div class="image-item" id="image-{{ image.id }}">
            <img src="{{ url_for('static', filename='images/' + image.filename) }}" alt="{{ image.filename }}" width="300">
        </div>
        {% endfor %}
    </div>

    <script>
        async function uploadImage() {
            const fileInput = document.getElementById('imageUpload');
            const file = fileInput.files[0];
            if (!file) return;

            const formData = new FormData();
            formData.append('file', file);

            const response = await fetch('/upload', {
                method: 'POST',
                body: formData
            });

            const result = await response.json();
            if (result.success) {
                alert('Image uploaded successfully');
                location.reload();
            } else {
                alert('Error uploading image');
            }
        }

        async function loadImages() {
            const response = await fetch('/images');
            const images = await response.json();
            const container = document.getElementById('imageContainer');
            container.innerHTML = '';

            images.forEach(image => {
                const div = document.createElement('div');
                div.className = 'image-item';
                div.id = `image-${image.id}`;

                const img = document.createElement('img');
                img.src = `/static/images/${image.filename}`;
                img.alt = image.filename;
                img.width = 300;

                div.appendChild(img);
                container.appendChild(div);
            });
        }

        document.addEventListener('DOMContentLoaded', loadImages);

        document.addEventListener('mousedown', e => {
            const imageItem = e.target.closest('.image-item');
            if (!imageItem) return;

            const rect = imageItem.getBoundingClientRect();
            const startX = e.clientX - rect.left;
            const startY = e.clientY - rect.top;

            const annotationBox = document.createElement('div');
            annotationBox.classList.add('annotation-box');
            annotationBox.style.left = `${startX}px`;
            annotationBox.style.top = `${startY}px`;
            imageItem.appendChild(annotationBox);

            document.addEventListener('mousemove', onMouseMove);
            document.addEventListener('mouseup', onMouseUp);

            function onMouseMove(e) {
                const endX = e.clientX - rect.left;
                const endY = e.clientY - rect.top;
                annotationBox.style.width = `${endX - startX}px`;
                annotationBox.style.height = `${endY - startY}px`;
            }

            function onMouseUp() {
                document.removeEventListener('mousemove', onMouseMove);
                document.removeEventListener('mouseup', onMouseUp);

                const boxRect = annotationBox.getBoundingClientRect();
                const annotationData = {
                    image_id: parseInt(imageItem.id.split('-')[1]),
                    annotations: [
                        {
                            x: boxRect.left - rect.left,
                            y: boxRect.top - rect.top,
                            width: boxRect.width,
                            height: boxRect.height
                        }
                    ]
                };

                fetch('/annotate', {
                    method: 'POST',
                    headers: {
                        'Content-Type': 'application/json'
                    },
                    body: JSON.stringify(annotationData)
                }).then(response => response.json())
                  .then(data => console.log(data))
                  .catch(error => console.error('Error:', error));
            }
        });
    </script>
</body>
</html>
```

### 7. 静态资源（static/images）
将需要标注的图片放置在`static/images`目录下。

### 8. 运行应用
```bash
python app.py
```

访问`http://127.0.0.1:5000/`即可看到标注平台的界面。

### 扩展功能
- **多样化的数据类型支持**：可以通过添加不同的路由和模板来支持文本、音频、视频等数据类型的标注。
- **自定义标注界面**：通过修改HTML和CSS来实现。
- **交互式标注体验**：利用JavaScript增强用户交互体验。
- **协作功能**：引入用户认证和权限管理。
- **数据管理与导出**：使用数据库和API来管理数据，并提供导出功能。
- **自动化数据标注**：集成机器学习模型进行预标注。
- **二次开发**：提供API文档和源码，方便开发者进行二次开发。

