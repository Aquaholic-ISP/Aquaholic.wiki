In views.py,  
```
class CalculateAuth(generic.DetailView):
    """A class that represents the calculation page view for authenticate user."""
    template_name = 'aquaholic/calculation_auth.html'

    def get(self, request, *args, **kwargs):
        return render(request, self.template_name, {'user': request.user})

    def post(self, request, *args, **kwargs):
        try:
            user = UserInfo.objects.get(user_id=request.user.id)
            user.weight = float(request.POST["weight"])
            user.exercise_time = float(request.POST["exercise_time"])
            user.water_amount_per_day = ((user.weight * KILOGRAM_TO_POUND * 0.5)
                                         + (user.exercise_time / 30) * 12) * OUNCES_TO_MILLILITER
            user.save()
            return render(request, self.template_name,
                          {'result': f"{user.water_amount_per_day:.2f}"})
        except ValueError:
            message = "Please, enter a positive number in both fields."
            return render(request, self.template_name,
                          {'message': message})
```
In calculation_auth.html,
```
<form action="{% url 'aquaholic:calculate_auth' user.id %}" method="POST">
        {% csrf_token%}
        <label style="font-size: 30px; position: relative;">Enter your weight (kg)</label>
        <input style="margin-left: 114px; font-size: 18px;" type="number" name="weight" min="0">
        <br>
        <label style="font-size: 30px;">Enter your exercise time (min)</label>
        <input style="margin-left: 65px; font-size: 18px;" type="number" name="exercise_time" min="0">
        <br>
        {% if message %}
            <p style="color: #B80000; font-size: 18px; margin-bottom: 0; margin-top: 10px;">{{message}}</p>
        {% endif %}
        <button type="submit" style="margin-top: 40px;">Calculate and Save</button>
</form>
```  


