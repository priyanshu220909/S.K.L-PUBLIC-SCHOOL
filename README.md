import React, { useState } from 'react';
import { Button } from "/components/ui/button";
import { Input } from "/components/ui/input";
import { Card, CardContent, CardHeader, CardTitle } from "/components/ui/card";
import { Label } from "/components/ui/label";

const SKLPublicSchoolWebsite = () => {
  const [isLoggedIn, setIsLoggedIn] = useState(false);
  const [username, setUsername] = useState('');
  const [password, setPassword] = useState('');
  const [showLogin, setShowLogin] = useState(false);

  const handleLogin = (e: React.FormEvent) => {
    e.preventDefault();
    if (username === 'sklpublicschool' && password === 'skl799177') {
      setIsLoggedIn(true);
      setShowLogin(false);
    }
  };

  const handleLogout = () => {
    setIsLoggedIn(false);
    setUsername('');
    setPassword('');
  };

  return (
    <div className="min-h-screen bg-gradient-to-b from-blue-50 to-white">
      {/* Navigation */}
      <nav className="bg-blue-800 text-white shadow-lg">
        <div className="container mx-auto px-4 py-4 flex justify-between items-center">
          <div className="flex items-center space-x-2">
            <div className="w-12 h-12 bg-white rounded-full flex items-center justify-center">
              <span className="text-blue-800 font-bold text-lg">SKL</span>
            </div>
            <h1 className="text-2xl font-bold">S.K.L PUBLIC SCHOOL</h1>
          </div>
          
          <div className="hidden md:flex space-x-8">
            <a href="#home" className="hover:text-blue-200 transition-colors">Home</a>
            <a href="#about" className="hover:text-blue-200 transition-colors">About</a>
            <a href="#academics" className="hover:text-blue-200 transition-colors">Academics</a>
            <a href="#contact" className="hover:text-blue-200 transition-colors">Contact</a>
          </div>

          <div className="flex items-center space-x-4">
            {!isLoggedIn ? (
              <Button 
                variant="secondary" 
                onClick={() => setShowLogin(true)}
                className="bg-white text-blue-800 hover:bg-blue-100"
              >
                Admin Login
              </Button>
            ) : (
              <Button 
                variant="destructive" 
                onClick={handleLogout}
              >
                Logout
              </Button>
            )}
            <Button className="md:hidden">Menu</Button>
          </div>
        </div>
      </nav>

      {/* Hero Section */}
      <section id="home" className="py-20 bg-blue-600 text-white">
        <div className="container mx-auto px-4 text-center">
          <h2 className="text-4xl md:text-6xl font-bold mb-6">
            Welcome to S.K.L PUBLIC SCHOOL
          </h2>
          <p className="text-xl md:text-2xl mb-8 opacity-90">
            Nurturing Young Minds from Nursery to Class 10
          </p>
          <div className="grid md:grid-cols-3 gap-8 mt-16">
            <Card className="bg-white text-blue-900">
              <CardHeader>
                <CardTitle>Quality Education</CardTitle>
              </CardHeader>
              <CardContent>
                <p>Comprehensive curriculum for holistic development of students</p>
              </CardContent>
            </Card>
            <Card className="bg-white text-blue-900">
              <CardHeader>
                <CardTitle>Experienced Faculty</CardTitle>
              </CardHeader>
              <CardContent>
                <p>Dedicated teachers committed to student success</p>
              </CardContent>
            </Card>
            <Card className="bg-white text-blue-900">
              <CardHeader>
                <CardTitle>Modern Facilities</CardTitle>
              </CardHeader>
              <CardContent>
                <p>State-of-the-art infrastructure for optimal learning</p>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* About Section */}
      <section id="about" className="py-20 bg-white">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl md:text-4xl font-bold text-center text-blue-800 mb-12">
            About Our School
          </h2>
          <div className="grid md:grid-cols-2 gap-12 items-center">
            <div>
              <img 
                src="https://placeholder-image-service.onrender.com/image/600x400?prompt=school building with modern architecture, playground, green surroundings, educational institution&id=school-building-001" 
                alt="S.K.L PUBLIC SCHOOL campus with modern building and playground facilities" 
                className="rounded-lg shadow-lg w-full"
              />
            </div>
            <div>
              <h3 className="text-2xl font-semibold text-blue-700 mb-4">
                Excellence in Education Since Establishment
              </h3>
              <p className="text-gray-700 mb-6 leading-relaxed">
                S.K.L PUBLIC SCHOOL is committed to providing quality education that nurtures 
                young minds and prepares them for future challenges. Our dedicated faculty and 
                modern facilities create an ideal learning environment for students from Nursery 
                to Class 10.
              </p>
              <p className="text-gray-700 leading-relaxed">
                Located in the serene surroundings of Udvat khera, Mohanlalganj, Lucknow, 
                our school offers a perfect blend of academic excellence and extracurricular 
                activities to ensure overall development of every student.
              </p>
            </div>
          </div>
        </div>
      </section>

      {/* Academics Section */}
      <section id="academics" className="py-20 bg-blue-50">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl md:text-4xl font-bold text-center text-blue-800 mb-12">
            Academic Programs
          </h2>
          <div className="grid md:grid-cols-3 gap-8">
            <Card>
              <CardHeader>
                <CardTitle className="text-blue-800">Pre-Primary (Nursery)</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-gray-700">
                  Foundational learning through play-way method, developing basic skills 
                  and social interaction in a nurturing environment.
                </p>
              </CardContent>
            </Card>
            <Card>
              <CardHeader>
                <CardTitle className="text-blue-800">Primary (1-5)</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-gray-700">
                  Building strong academic foundations with focus on literacy, numeracy, 
                  and holistic development through various activities.
                </p>
              </CardContent>
            </Card>
            <Card>
              <CardHeader>
                <CardTitle className="text-blue-800">Secondary (6-10)</CardTitle>
              </CardHeader>
              <CardContent>
                <p className="text-gray-700">
                  Comprehensive curriculum preparing students for board examinations with 
                  emphasis on critical thinking and application-based learning.
                </p>
              </CardContent>
            </Card>
          </div>
        </div>
      </section>

      {/* Facilities Section */}
      <section className="py-20 bg-white">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl md:text-4xl font-bold text-center text-blue-800 mb-12">
            Our Facilities
          </h2>
          <div className="grid md:grid-cols-2 lg:grid-cols-4 gap-6">
            <div className="text-center">
              <img 
                src="https://placeholder-image-service.onrender.com/image/300x200?prompt=school library with bookshelves, reading tables, students studying&id=library-001" 
                alt="Well-stocked school library with modern reading facilities" 
                className="rounded-lg mb-4 w-full h-48 object-cover"
              />
              <h4 className="font-semibold text-blue-700">Library</h4>
            </div>
            <div className="text-center">
              <img 
                src="https://placeholder-image-service.onrender.com/image/300x200?prompt=school science laboratory with equipment, microscopes, chemicals&id=lab-001" 
                alt="Fully equipped science laboratory for practical learning" 
                className="rounded-lg mb-4 w-full h-48 object-cover"
              />
              <h4 className="font-semibold text-blue-700">Science Lab</h4>
            </div>
            <div className="text-center">
              <img 
                src="https://placeholder-image-service.onrender.com/image/300x200?prompt=school computer lab with computers, monitors, students working&id=computer-lab-001" 
                alt="Modern computer laboratory with latest technology" 
                className="rounded-lg mb-4 w-full h-48 object-cover"
              />
              <h4 className="font-semibold text-blue-700">Computer Lab</h4>
            </div>
            <div className="text-center">
              <img 
                src="https://placeholder-image-service.onrender.com/image/300x200?prompt=school playground with sports equipment, children playing&id=playground-001" 
                alt="Spacious playground for sports and physical activities" 
                className="rounded-lg mb-4 w-full h-48 object-cover"
              />
              <h4 className="font-semibold text-blue-700">Playground</h4>
            </div>
          </div>
        </div>
      </section>

      {/* Contact Section */}
      <section id="contact" className="py-20 bg-blue-600 text-white">
        <div className="container mx-auto px-4">
          <h2 className="text-3xl md:text-4xl font-bold text-center mb-12">
            Contact Us
          </h2>
          <div className="grid md:grid-cols-2 gap-12">
            <div>
              <h3 className="text-2xl font-semibold mb-6">Get in Touch</h3>
              <div className="space-y-4">
                <div>
                  <h4 className="font-semibold text-blue-200">Address</h4>
                  <p>Udvat khera, Mohanlalganj, LUCKNOW</p>
                </div>
                <div>
                  <h4 className="font-semibold text-blue-200">Phone Numbers</h4>
                  <p>9005495660, 7991775551</p>
                </div>
                <div>
                  <h4 className="font-semibold text-blue-200">Email</h4>
                  <p>priyanshu55517@gmail.com</p>
                </div>
              </div>
            </div>
            <div>
              <img 
                src="https://placeholder-image-service.onrender.com/image/500x300?prompt=school location map showing Udvat khera Mohanlalganj Lucknow area&id=map-001" 
                alt="Location map of S.K.L PUBLIC SCHOOL in Udvat khera, Mohanlalganj, Lucknow" 
                className="rounded-lg w-full h-64 object-cover"
              />
            </div>
          </div>
        </div>
      </section>

      {/* Footer */}
      <footer className="bg-blue-900 text-white py-8">
        <div className="container mx-auto px-4 text-center">
          <p>&copy; 2024 S.K.L PUBLIC SCHOOL. All rights reserved.</p>
          <p className="mt-2 text-blue-200">Nursery to Class 10 | Affiliated Education Institution</p>
        </div>
      </footer>

      {/* Login Modal */}
      {showLogin && (
        <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50">
          <Card className="w-full max-w-md mx-4">
            <CardHeader>
              <CardTitle>Admin Login</CardTitle>
            </CardHeader>
            <CardContent>
              <form onSubmit={handleLogin} className="space-y-4">
                <div>
                  <Label htmlFor="username">Username</Label>
                  <Input
                    id="username"
                    type="text"
                    value={username}
                    onChange={(e) => setUsername(e.target.value)}
                    placeholder="Enter username"
                    required
                  />
                </div>
                <div>
                  <Label htmlFor="password">Password</Label>
                  <Input
                    id="password"
                    type="password"
                    value={password}
                    onChange={(e) => setPassword(e.target.value)}
                    placeholder="Enter password"
                    required
                  />
                </div>
                <div className="flex space-x-4">
                  <Button type="submit" className="flex-1">
                    Login
                  </Button>
                  <Button
                    type="button"
                    variant="outline"
                    onClick={() => setShowLogin(false)}
                    className="flex-1"
                  >
                    Cancel
                  </Button>
                </div>
              </form>
            </CardContent>
          </Card>
        </div>
      )}
    </div>
  );
};

export default SKLPublicSchoolWebsite;
