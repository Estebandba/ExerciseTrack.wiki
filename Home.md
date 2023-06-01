![Code](https://images.unsplash.com/photo-1516259762381-22954d7d3ad2?ixlib=rb-4.0.3&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D&auto=format&fit=crop&w=2978&h=500&q=80)

# Test TypeScript KB
This is a test for a knowledge base POC for TypeScript documentation.
``` ts
interface Point {
  x: number;
  y: number;
}

function calculateDistance(point1: Point, point2: Point): number {
  const dx = point2.x - point1.x;
  const dy = point2.y - point1.y;
  return Math.sqrt(dx * dx + dy * dy);
}

function greet(name: string): string {
  return `Hello, ${name}!`;
}

function generateRandomNumber(min: number, max: number): number {
  return Math.floor(Math.random() * (max - min + 1)) + min;
}

const pointA: Point = { x: 0, y: 0 };
const pointB: Point = { x: 3, y: 4 };

const distance = calculateDistance(pointA, pointB);
console.log(`The distance between pointA and pointB is ${distance}`);

const greeting = greet("Alice");
console.log(greeting);

const randomNum = generateRandomNumber(1, 10);
console.log(`Random number: ${randomNum}`);